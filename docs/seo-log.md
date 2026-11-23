# SEO-log

Én linje pr. routine-kørsel: dato · fund · handling · PR · næste skridt.

| Dato | Fund | Handling | PR | Næste skridt |
|---|---|---|---|---|
| 2026-11-23 | (1) Live-tjek umuligt: `bikerbasen.dk` svarer 403 fra cloud-sandboxens proxy (CONNECT-tunnel afvist), så sitemap/robots/status/canonical live er ikke verificeret. Lokalt: `node scripts/seo-audit.js` = 105 sider, 78 indekserbare, 0 fund; sitemap har 78 URL'er. (2) Friskhed: seneste `lastmod` i sitemap er 2026-10-27 (~27 dage) — over 14-dages-grænsen; lageret/deploy ser ud til at være frosset (jf. åben beslutning "crawl udløser ikke deploy"). Crawleren er ikke kørt. (3) Guide-påstande: guide 3 og guide-brugt-motorcykel nævner allerede ophævelsen af syn ved ejerskifte pr. 1. januar 2027 (BEK 259/2026); reglen gælder stadig til 31.12.2026, så ingen ændring nu — verificér mod retsinformation.dk i december og omskriv datobundne formuleringer i januar 2027. | Ingen kodeændring (intet verificerbart grundlag for en forbedring uden live-data). Kun denne logfil. | denne PR | Ejeren: tillad `bikerbasen.dk` i sandbox-netværket eller giv anden live-adgang; afgør om crawl/deploy skal køres (friskhed). Næste kørsel: gentag live-tjek, vurdér nye søgeintentioner mod tærsklerne i `scripts/seo-sider.js`. |
