# FPL League Tracker (Static)

A single-page FPL mini-league tracker that runs entirely in the browser. No backend needed — hosted free on GitHub Pages.

## Features

- Gameweek standings with TOP 5 badges and AKPO (last place) tag
- Season overall standings with movement arrows
- Biggest Winner / Biggest Loser sidebar (rank movement)
- Podium for top 3 with medal icons
- Transfer hit costs shown alongside raw points
- Gameweek navigation (arrow keys or buttons)
- Auto-refresh every 60 seconds for live gameweeks
- Mobile responsive

## Setup

1. **Fork this repo** (or clone and push to your own)
2. Go to **Settings > Pages** in your GitHub repo
3. Set Source to **Deploy from a branch**, branch: `main`, folder: `/ (root)`
4. Your site will be live at `https://<username>.github.io/<repo-name>/`

## Configuration

Edit `index.html` and change the `LEAGUE_ID` constant at the top of the `<script>` section:

```js
const LEAGUE_ID = 598074;  // Change to your league ID
```

## CORS Proxy

The FPL API doesn't allow browser requests (no CORS headers). This app uses free public CORS proxies with automatic fallback. If all proxies fail, the app will show an error — just refresh after a few seconds.

The proxy list can be customized in the `CORS_PROXIES` array.

For maximum reliability, deploy your own Cloudflare Worker (free tier: 100k requests/day):

1. Go to [Cloudflare Workers](https://workers.cloudflare.com/)
2. Create a new Worker with this code:

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    const target = url.searchParams.get("url");
    if (!target || !target.startsWith("https://fantasy.premierleague.com/")) {
      return new Response("Invalid target", { status: 400 });
    }
    const resp = await fetch(target, { headers: { "User-Agent": "FPL-Tracker/1.0" } });
    const body = await resp.text();
    return new Response(body, {
      status: resp.status,
      headers: {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
      },
    });
  },
};
```

3. Add your Worker URL as the first entry in `CORS_PROXIES`:

```js
const CORS_PROXIES = [
    "https://your-worker.your-subdomain.workers.dev/?url=",
    "https://api.codetabs.com/v1/proxy?quest=",
    ...
];
```

## License

MIT
