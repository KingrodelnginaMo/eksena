# Eksena script planner

Gumagawa ng shoot-ready na script para sa short videos (TikTok, Reels, Shorts) sa English, Tagalog o Taglish.

- **Front-end:** `index.html` at `config.js`, static na site para sa GitHub Pages.
- **Backend:** `worker/`, isang Cloudflare Worker na tumatawag sa Claude API. Dito lang nakatago ang API key.

```
index.html          ang buong app
config.js           dito ilalagay ang URL ng Worker
worker/src/index.js ang backend
worker/wrangler.toml settings ng backend
```

## Ang kailangan mo

1. GitHub account.
2. Cloudflare account (sapat ang free plan para sa Worker).
3. Anthropic API key mula sa https://console.anthropic.com. **May bayad ito kada gamit**, at ikaw ang sisingilin sa bawat script na gagawin ng kahit sinong bisita.

## Paano i-deploy

Maaaring iba nang kaunti ang pangalan ng mga menu sa GitHub at Cloudflare kaysa sa nakasulat dito.

### 1. Ilagay ang code sa GitHub

Gumawa ng bagong **public** na repository (halimbawa `eksena`) at i-upload ang lahat ng laman ng folder na ito, kasama ang `worker` folder at ang `.nojekyll` file.

### 2. I-deploy ang backend sa Cloudflare

Sa Cloudflare dashboard, pumunta sa Workers, gumawa ng bagong Worker mula sa isang Git repository, at piliin ang repo mo. Itakda ang:

- Root directory: `worker`
- Deploy command: `npx wrangler deploy`

Kung may terminal ka, puwede rin ito:

```
cd worker
npx wrangler deploy
```

### 3. Ilagay ang API key bilang secret

Sa settings ng Worker, magdagdag ng **secret** (hindi plain variable) na ang pangalan ay eksaktong:

```
ANTHROPIC_API_KEY
```

O sa terminal: `npx wrangler secret put ANTHROPIC_API_KEY`

Huwag ilagay ang key sa `config.js`, sa `wrangler.toml`, o kahit saan sa repo. Makikita iyon ng lahat.

### 4. Ikonekta ang front-end sa backend

Kopyahin ang URL ng Worker mo (mukhang `https://eksena-api.pangalan-mo.workers.dev`). Buksan mo ito sa browser; dapat lumabas ang `{"ok":true,"service":"eksena-api"}`.

Ilagay ito sa `config.js`:

```js
window.EKSENA_API = "https://eksena-api.pangalan-mo.workers.dev";
```

### 5. I-on ang GitHub Pages

Sa repo: Settings, Pages, piliin ang "Deploy from a branch", branch `main`, folder `/ (root)`. Pagkalipas ng ilang minuto, bukas na ang site sa `https://USERNAME.github.io/eksena/`.

### 6. Isara ang backend sa ibang site

Sa `worker/wrangler.toml`, palitan ang `"*"` ng address ng site mo, walang path sa dulo:

```toml
ALLOWED_ORIGINS = "https://USERNAME.github.io"
```

Hinaharangan nito ang ibang website na gumamit ng backend mo mula sa browser. Hindi nito napipigilan ang taong direktang tumatawag sa API gamit ang script, kaya mahalaga pa rin ang hakbang 7.

### 7. Limitahan ang gastos

- May limit nang 6 na request kada minuto bawat IP address (nasa `wrangler.toml`). Walang pang-araw-araw na limit ang app.
- Maglagay ng spend limit sa Anthropic Console para may hangganan ang buwanang singil kahit dumami ang gumagamit.
- Para makatipid, puwede mong palitan ang `MODEL` sa `wrangler.toml` ng mas murang model.

## Mga dapat malaman

- Ang brief at product photo ay ipinapadala sa Claude API ng Anthropic para masulat ang script. Walang sine-save ang Worker.
- Ang huling script at mga sagot sa form ay naka-save lang sa browser ng gumagamit (localStorage).
- Nasubukan ang backend at front-end gamit ang pekeng sagot ng AI. Ang totoong tawag sa Claude API ay masusubukan lang kapag nailagay mo na ang sarili mong key.
