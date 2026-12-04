import { getDb } from '../lib/db.js';

export default async function handler(req, res) {
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'POST,OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
  if (req.method === 'OPTIONS') return res.status(200).end();

  if (req.method !== 'POST') return res.status(405).json({ error: 'Method not allowed' });

  const sql = getDb();
  const { type } = req.body || {};
  if (!type) return res.status(400).json({ error: 'type required' });

  try {
    // Delete agents of this type (bids and results cascade via FK)
    await sql`DELETE FROM agents WHERE agent_type = ${type}`;
    // Delete shifts of this type (bids referencing them already cascaded above)
    await sql`DELETE FROM shifts WHERE shift_type = ${type}`;

    return res.status(200).json({ message: 'Full reset complete for ' + type });
  } catch (err) {
    console.error(err);
    return res.status(500).json({ error: err.message });
  }
}
