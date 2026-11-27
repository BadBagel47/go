# BACKLOG

Prioritet: Hög, Medel, Låg.

## Öppet

| ID | Typ | Prio | Beskrivning | Status |
|----|-----|------|-------------|--------|
| D-001 | Planering | Hög | Arkitektur: Cloudflare Worker + D1-databas på `go.trythis.one`, adminsida skyddad med Cloudflare Access, automatisk deploy från GitHub. | Beslutad |
| F-002 | Funktion | Hög | Vidarebefordran: `go.trythis.one/<kortnamn>` → destination. Skiftlägesokänsligt. Tom neutral sida på roten och för okända kortnamn. | |
| F-003 | Funktion | Hög | Adminsida (fungerar på mobil): skapa länk med eget eller slumpat kortnamn, ändra destination, ta bort länk, lista och sök. | Parkerad 2026-11-27: ägaren funderar på en gemensam adminsida för alla tjänster på trythis.one |
| F-004 | Funktion | Hög | Inloggningsskydd för länktjänstens API (och adminsidan när den finns), Cloudflare Access. | |
| F-005 | Funktion | Hög | Klickstatistik per länk (antal och senaste klick), utan personuppgifter om besökare. | |
| F-006 | Funktion | Hög | Automatisk publicering från GitHub till Cloudflare. | |
| F-007 | Funktion | Medel | Lägga till länk via dela-menyn / Genvägar på iPhone. | |
| F-008 | Funktion | Låg | Länkar med variabel, t.ex. `go/gh/<repo>` → `github.com/BadBagel47/<repo>`. | |
| F-009 | Funktion | Låg | QR-kod per länk på adminsidan. | |
| F-010 | Funktion | Låg | Instruktion för webbläsargenväg så att "go cv" i adressfältet fungerar. | |
| F-011 | Funktion | Låg | Länkar som slutar gälla ett visst datum. | |
| F-012 | Funktion | Hög | API för länkhantering (skapa med eget/slumpat kortnamn, ändra destination, ta bort, lista, statistik), byggt så att en framtida gemensam adminsida för trythis.one kan använda det. | |

## Proposed runs

Prioriterat för: en fungerande tjänst så snabbt som möjligt, adminsidan avvaktar

- **A** – stark modell, hög nivå – Grundtjänsten utan adminsida (D-001)
  - F-002 – Vidarebefordran med neutral sida för rot och okända kortnamn
  - F-012 – API för att skapa, ändra, ta bort och lista länkar
  - F-004 – Inloggningsskydd för API:t
  - F-005 – Klickräkning utan personuppgifter
  - F-006 – Automatisk publicering från GitHub
  - Frågor: borttagning (papperskorg rek.), inloggning (Cloudflare Access med en inloggning för alla trythis.one-tjänster rek.), hur länkar läggs till tills adminsidan finns (Cloudflares databaskonsol enligt instruktion rek.)
- **B** – standardmodell, medelnivå – Lägga till från iPhone – bygger på A
  - F-007 – Dela-menyn / Genvägar på iPhone
- **C** – standardmodell, medelnivå – Extrafinesser – bygger på A
  - F-008, F-010, F-011 (F-009 QR-kod hör till adminsidan)

Parkerat: F-003 (adminsidan)

## Klart

(inget ännu)
