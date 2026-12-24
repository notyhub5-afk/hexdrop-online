import { AwsClient } from 'aws4fetch';

const ENDPOINT = 'https://s3.us-east-005.backblazeb2.com';
const MAX = 300 * 1024 * 1024;
const json = (data, status = 200) => Response.json(data, { status, headers: { 'cache-control': 'no-store' } });

function client() {
  return new AwsClient({ accessKeyId: process.env.B2_KEY_ID, secretAccessKey: process.env.B2_APP_KEY, service: 's3', region: 'us-east-005' });
}
const base = () => `${ENDPOINT}/${process.env.B2_BUCKET}`;
const enc = key => key.split('/').map(encodeURIComponent).join('/');

async function sign(url, method, headers) {
  const r = await client().sign(url, { method, headers, aws: { signQuery: true, allHeaders: true } });
  return r.url;
}

// one-time: allow this website to upload to the bucket
async function setup(origin) {
  const id = process.env.B2_MASTER_ID, key = process.env.B2_MASTER_KEY;
  if (!id || !key) return json({ error: 'Add B2_MASTER_ID and B2_MASTER_KEY, then redeploy' }, 400);
  const auth = await (await fetch('https://api.backblazeb2.com/b2api/v3/b2_authorize_account', {
    headers: { authorization: 'Basic ' + Buffer.from(`${id}:${key}`).toString('base64') } })).json();
  if (!auth.authorizationToken) return json({ error: 'Master key is wrong' }, 401);
  const api = auth.apiInfo.storageApi.apiUrl + '/b2api/v3/';
  const call = async (name, body) => (await fetch(api + name, { method: 'POST',
    headers: { authorization: auth.authorizationToken }, body: JSON.stringify(body) })).json();
  const list = await call('b2_list_buckets', { accountId: auth.accountId, bucketName: process.env.B2_BUCKET });
  const bucket = list.buckets && list.buckets[0];
  if (!bucket) return json({ error: 'Bucket not found' }, 404);
  const done = await call('b2_update_bucket', { accountId: auth.accountId, bucketId: bucket.bucketId,
    corsRules: [{ corsRuleName: 'website', allowedOrigins: [origin], allowedOperations: ['s3_put', 's3_get', 's3_head'],
      allowedHeaders: ['*'], maxAgeSeconds: 3600 }] });
  return done.bucketId ? json({ ok: 'Setup complete. Now delete B2_MASTER_ID and B2_MASTER_KEY.' }) : json({ error: done.message }, 500);
}

export default async (req) => {
  const url = new URL(req.url);
  if (url.searchParams.has('setup')) return setup(url.origin);
  if (!process.env.B2_KEY_ID || !process.env.B2_APP_KEY || !process.env.B2_BUCKET) return json({ error: 'Storage keys missing' }, 500);

  if (req.method === 'POST') {
    const { name, size, type } = await req.json().catch(() => ({}));
    if (!name || !Number.isInteger(size) || size < 0 || size > MAX) return json({ error: 'File must be 300MB or smaller' }, 400);
    const slug = [...crypto.getRandomValues(new Uint8Array(10))].map(b => 'abcdefghijkmnpqrstuvwxyz23456789'[b % 32]).join('');
    const safe = String(name).replace(/[\/\\\x00-\x1f]/g, '_').slice(-120);
    const headers = { 'content-length': String(size), 'content-type': String(type || 'application/octet-stream') };
    const upload = await sign(`${base()}/${enc(`f/${slug}/${safe}`)}?X-Amz-Expires=3600`, 'PUT', headers);
    return json({ slug, upload, contentType: headers['content-type'] });
  }

  const slug = url.searchParams.get('slug') || '';
  if (!/^[a-z0-9]{5,14}$/.test(slug)) return json({ error: 'Bad link' }, 400);
  const res = await client().fetch(`${base()}?list-type=2&max-keys=1&prefix=f/${slug}/`);
  if (!res.ok) return json({ error: 'Storage error' }, 502);
  const xml = await res.text();
  const unxml = s => s.replace(/&quot;/g, '"').replace(/&apos;/g, "'").replace(/&lt;/g, '<').replace(/&gt;/g, '>').replace(/&amp;/g, '&');
  const key = xml.match(/<Key>([^<]*)<\/Key>/);
  if (!key) return json({ error: 'File not found' }, 404);
  const full = unxml(key[1]);
  const name = full.split('/').slice(2).join('/');
  const q = new URLSearchParams({ 'X-Amz-Expires': '3600', 'response-content-disposition': `attachment; filename*=UTF-8''${encodeURIComponent(name)}` });
  return json({
    name,
    size: +xml.match(/<Size>(\d+)<\/Size>/)[1],
    created: Date.parse(xml.match(/<LastModified>([^<]+)</)[1]),
    url: await sign(`${base()}/${enc(full)}?${q}`, 'GET')
  });
};
