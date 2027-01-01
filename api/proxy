export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ status: 'error', message: 'Method not allowed' });
  }
  const gasUrl = process.env.GAS_WEBAPP_URL;
  if (!gasUrl) {
    return res.status(500).json({ status: 'error', message: 'GAS_WEBAPP_URL belum diset di Vercel.' });
  }
  try {
    const body = typeof req.body === 'string' ? JSON.parse(req.body || '{}') : (req.body || {});
    const upstream = await fetch(gasUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        action: body.action || '',
        args: Array.isArray(body.args) ? body.args : [],
        secret: process.env.API_SECRET || ''
      }),
      redirect: 'follow'
    });
    const text = await upstream.text();
    return res.status(200).json(JSON.parse(text));
  } catch (err) {
    return res.status(502).json({ status: 'error', message: 'Gagal memanggil GAS: ' + (err.message || err) });
  }
}
