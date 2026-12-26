# SGA Trader — Status & Break-glass page

Independent, static status page hosted on **GitHub Pages** (off our own droplets
and off Cloudflare) so it stays reachable during a main-site / CDN / DNS outage.

- Lists every SGA app with a site and the sgaSim books it feeds (`APPS` in `index.html`;
  add new apps there). Probed every 60 s by loading a small image or stylesheet from the
  app itself, so a Cloudflare error page counts as down.
- Emergency access without Cloudflare: `structure.`, `crypto.` and `auth.sgatrader-status.com` are A
  records to the relay droplet sga-relay-nyc1 (104.248.55.173), which forwards over the DO
  private network to nginx :8310 on sga-core (sgaStructure and crypto: on over the tailnet to their droplets).
- IPFS mirror: a node on the same relay (`ipfs.service`) pins this page and publishes it under the
  IPNS name in `index.html`. `status-mirror-sync.timer` picks up a change on main within 15 min.
  The Web3 name sgacrypto.x holds a fixed CID, so its record (Unstoppable Domains dashboard,
  `ipfs.html.value`) has to be set by hand after a change: `cat /var/lib/ipfs/mirror/cid`.
- No build step — plain `index.html`. Edit + push to deploy.

## Custom domain
`CNAME` points the site at **sgatrader-status.com**. At the registrar (a
**non-Cloudflare** registrar, on purpose), add:

    CNAME  sgatrader-status.com  ->  visionkraftconsulting.github.io.

(or an apex `ALIAS`/`ANAME`, or GitHub Pages A records 185.199.108–111.153).

## Telegram button
Set `TELEGRAM_URL` at the top of `index.html` to your channel
(e.g. `https://t.me/sgatrader_status`) to show the announcements button.

This is part of the [RESILIENCE_PLAN](../sgaEMA/RESILIENCE_PLAN.md) — item P0-1.
