# HANDOFF

Agentregler: v1.14
Inventory: 2026-11-26
Projektspråk: English (produkttext och README)

## Vad projektet är
Personlig länkförkortare på `go.trythis.one/<kortnamn>`. Bara ägaren använder den.

## Nuläge
- Repot var tomt vid första sessionen (2026-11-26). Inga brancher, PR:er eller issues fanns.
- Arkitektur bestämd (D-001), inget byggt ännu. Nästa steg: körförslag A i BACKLOG.md.

## Publicering
Planerat: Cloudflare Worker på `go.trythis.one`, deployas automatiskt från GitHub (Cloudflare Workers Builds). Ej uppsatt ännu.

## Decisions
- 2026-11-26: Domänen trythis.one hanteras i Cloudflare.
- 2026-11-26: Klickstatistik och att kunna lägga till länkar direkt från mobilen behövs → egen tjänst på Cloudflare Workers med databas (D-001).
- 2026-11-26: Länklistan ska vara hemlig. Länkarna lagras i databasen, aldrig i repot. Ägaren godkände rekommendationen "privat repo" (repot är publikt 2026-11-26; att göra det privat är ett manuellt steg på github.com).
- 2026-11-26: `go.trythis.one` utan kortnamn visar en tom, neutral sida.
- 2026-11-26: Kortnamn väljs själv (t.ex. `go/cv`), med slumpat kortnamn som reserv. Destinationen ska kunna ändras och länkar ska kunna tas bort.

- 2026-11-27: Adminsidan (F-003) avvaktar. Ägaren funderar på en gemensam adminsida där man väljer tjänst, för alla sina tjänster på trythis.one. Länktjänsten byggs därför med ett API som en sådan sida kan använda (F-012).

## One-time actions
- Väntar: koppla repot till Cloudflare (Workers Builds) så att varje push till main publiceras.
- Väntar: skydda länktjänstens API (och senare adminsidan) med Cloudflare Access.

## Miljöns begränsningar (2026-11-26)
- Agenten har ingen åtkomst till Cloudflare-kontot: kan testa lokalt men inte publicera eller ändra DNS/Access själv.

## Senaste
- 2026-11-27: Adminsidan parkerad i väntan på beslut om gemensam adminsida. Körförslaget uppdaterat.
- 2026-11-26: Första session. Agentregler, HANDOFF och backlog uppsatta. Arkitektur vald.
