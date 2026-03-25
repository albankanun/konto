# Konto — Sistem Financiar Sh.p.k · Kosovë

> Menaxhim faturash, shpenzimesh, TAK/EDI, TVSH, kontabilitet të plotë.

## Deploy në 3 mënyra

### 1. Vercel (falas, më i lehtë)
```bash
npm i -g vercel
cd konto-deploy
vercel
# Pastaj shto domain GoDaddy në Vercel dashboard
```

### 2. Railway
1. Shko te [railway.app](https://railway.app) → New Project → Deploy from GitHub
2. Lidhe repo-n tënd GitHub
3. Railway e zbulon automatikisht dhe e deplojo

### 3. Çdo VPS (InMotion, DigitalOcean, etj.)
```bash
git clone https://github.com/YTI_USERI/konto.git
cd konto
npm install
# Me PM2:
npm install -g pm2
pm2 start server.js --name konto
pm2 save && pm2 startup
# Me Nginx reverse proxy te porta 80/443
```

## GoDaddy Domain — 3 hapa
1. **Vercel**: Settings → Domains → Add domain → shto `yourdomain.com`
2. **GoDaddy DNS**: Shko DNS → shtoni `A record` me IP-në e Vercel (`76.76.21.21`) ose CNAME `cname.vercel-dns.com`
3. **SSL**: Automatik nga Vercel/Railway

## Struktura
```
konto-deploy/
├── public/
│   └── index.html    ← E gjithë aplikacioni (SPA, offline-capable)
├── server.js          ← Express minimal server
├── package.json
├── vercel.json        ← Konfigurimi Vercel
├── railway.toml       ← Konfigurimi Railway
└── README.md
```

## Funksionon edhe offline
Hape `public/index.html` direkt në browser — pa server, pa internet.
