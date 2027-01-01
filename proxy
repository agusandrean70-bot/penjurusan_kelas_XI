module.exports = async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ status: 'error', message: 'Method not allowed' });
  }

  const gasUrl = process.env.GAS_WEBAPP_URL;
  if (!gasUrl) {
    return res.status(500).json({ status: 'error', message: 'Environment variable GAS_WEBAPP_URL belum diset di Vercel.' });
  }

  try {
    const body = typeof req.body === 'string' ? JSON.parse(req.body || '{}') : (req.body || {});
    const payload = {
      action: body.action || '',
      args: Array.isArray(body.args) ? body.args : [],
      secret: process.env.API_SECRET || ''
    };

    const upstream = await fetch(gasUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
      redirect: 'follow'
    });

    const text = await upstream.text();
    let data;
    try {
      data = JSON.parse(text);
    } catch (e) {
      return res.status(502).json({
        status: 'error',
        message: 'Respons dari Google Apps Script bukan JSON valid. Pastikan sudah Deploy versi terbaru.'
      });
    }

    return res.status(200).json(data);
  } catch (err) {
    return res.status(500).json({ status: 'error', message: err.message || 'Gagal menghubungi backend.' });
  }
};
