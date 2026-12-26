# Eksena script planner

Gumagawa ng shoot-ready na script para sa short videos (TikTok, Reels, Shorts) sa English, Tagalog o Taglish.

- **Front-end:** `index.html` at `config.js`, static na site para sa GitHub Pages.
- **Backend:** `worker/`, isang Cloudflare Worker na gumagamit ng Workers AI. Walang API key.

```
index.html          ang buong app
config.js           dito ilalagay ang URL ng Worker
worker/src/index.js ang backend
worker/wrangler.toml settings ng backend
```

## Ang kailangan mo

1. GitHub account.
2. Cloudflare account sa **Workers Free** plan. Walang credit card o API key na kailangan.

## Paano i-deploy

Maaaring iba nang kaunti ang pangalan ng mga menu sa GitHub at Cloudflare kaysa sa nakasulat dito.

### 1. I-deploy ang backend sa Cloudflare

Sa Cloudflare dashboard, pumunta sa Workers, gumawa ng bagong Worker mula sa Git repository na ito, at itakda ang:

- Project name: `eksena-api`
- Root directory: `worker`
- Deploy command: `npx wrangler deploy`

### 2. Ikonekta ang front-end sa backend

Buksan ang URL ng Worker sa browser; dapat lumabas ang `{"ok":true,"service":"eksena-api"}`. Ilagay ito sa `config.js`:

```js
window.EKSENA_API = "https://eksena-api.pangalan-mo.workers.dev";
```

### 3. I-on ang GitHub Pages

Sa repo: Settings, Pages, piliin ang "Deploy from a branch", branch `main`, folder `/ (root)`. Lalabas ang site sa https://kingrodelnginamo.github.io/eksena/.

Kung lilipat ng address ang site, palitan din ang `ALLOWED_ORIGINS` sa `worker/wrangler.toml`.

## Mga limit

- 10,000 neurons kada araw ang libre sa Workers AI, pinaghahatian ng lahat ng gumagamit. Nagre-reset ito tuwing 8:00 AM oras sa Pilipinas.
- Sa Workers Free plan, titigil lang ang paggawa ng script kapag naubos ito. Kung lilipat ka sa Workers Paid, may bayad na ang lampas doon.
- 6 na request kada minuto bawat IP address (nasa `wrangler.toml`).

## Mga dapat malaman

- Ang brief at product photo ay ipinapadala sa Cloudflare Workers AI para masulat ang script. Walang sine-save ang Worker.
- Ang huling script at mga sagot sa form ay naka-save lang sa browser ng gumagamit (localStorage).
- Puwedeng palitan ang `MODEL` sa `wrangler.toml` ng ibang Workers AI model. Tingnan muna kung kasama ito sa Free plan.
