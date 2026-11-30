# SEO-log

| Dato | Fund | Handling | PR | Næste skridt |
|---|---|---|---|---|
| 2026-11-30 | Live-tjek (sitemap/robots/HTTP 200/canonical) kunne IKKE udføres: sandkassens proxy afviste bikerbasen.dk (HTTP 403). Lokalt: `node scripts/seo-audit.js` = 105 sider, 78 indekserbare, 0 fund; sitemap.xml i repoet har 78 URL'er. Friskhed ('bekræftet senest') kan ikke aflæses statisk — hentes fra lageret i browseren. Guide 3 (`scripts/guides-data.js`) nævner allerede ophævelsen af syn ved ejerskifte pr. 1.1.2027 (BEK 259/2026); ikke re-verificeret mod retsinformation.dk (ingen netadgang). | Ingen kodeændring; kun denne log. | (denne PR) | Ejer: tillad bikerbasen.dk, retsinformation.dk og borger.dk i routinens netværkspolitik. Næste kørsel: verificér guide 3 i januar 2027 (omskriv til datid, når datoen er passeret), og kør live-tjek. |
