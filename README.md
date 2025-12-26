# IBTIDENT – Site de souscription (v3)
- CGV ULTRA (acceptation obligatoire)
- Preuve de consentement (SHA-256) stockée dans Stripe metadata
- Contrat PDF téléchargeable après paiement (/success)
- **Archivage permanent** du PDF via **Vercel Blob** (si configuré)

## Démarrage
```bash
npm install
cp .env.example .env.local
npm run dev
```

## Archivage permanent (Vercel Blob)
Sur Vercel, ajoute `BLOB_READ_WRITE_TOKEN` (Storage → Blob → Tokens).
Optionnel: `BLOB_STORE_PREFIX` pour nommer le dossier (par défaut: ibtident-contracts).

Si non configuré, le PDF reste **régénérable** à partir des metadata Stripe, mais ne sera pas stocké.
