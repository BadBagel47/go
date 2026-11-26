# BACKLOG

Prioritet: Hög, Medel, Låg.

## Öppet

| ID | Typ | Prio | Beskrivning | Status |
|----|-----|------|-------------|--------|
| D-001 | Planering | Hög | Arkitektur: Cloudflare Worker + D1-databas på `go.trythis.one`, adminsida skyddad med Cloudflare Access, automatisk deploy från GitHub. | Beslutad |
| F-002 | Funktion | Hög | Vidarebefordran: `go.trythis.one/<kortnamn>` → destination. Skiftlägesokänsligt. Tom neutral sida på roten och för okända kortnamn. | |
| F-003 | Funktion | Hög | Adminsida (fungerar på mobil): skapa länk med eget eller slumpat kortnamn, ändra destination, ta bort länk, lista och sök. | |
| F-004 | Funktion | Hög | Inloggningsskydd för adminsidan och dess API (Cloudflare Access). | |
| F-005 | Funktion | Hög | Klickstatistik per länk (antal och senaste klick), utan personuppgifter om besökare. | |
| F-006 | Funktion | Hög | Automatisk publicering från GitHub till Cloudflare. | |
| F-007 | Funktion | Medel | Lägga till länk via dela-menyn / Genvägar på iPhone. | |
| F-008 | Funktion | Låg | Länkar med variabel, t.ex. `go/gh/<repo>` → `github.com/BadBagel47/<repo>`. | |
| F-009 | Funktion | Låg | QR-kod per länk på adminsidan. | |
| F-010 | Funktion | Låg | Instruktion för webbläsargenväg så att "go cv" i adressfältet fungerar. | |
| F-011 | Funktion | Låg | Länkar som slutar gälla ett visst datum. | |

## Proposed runs

Prioriterat för: en fungerande tjänst så snabbt som möjligt

- **A** – stark modell, hög nivå – Grundtjänsten (D-001)
  - F-002 – Vidarebefordran med neutral sida för rot och okända kortnamn
  - F-003 – Adminsida för att skapa, ändra, ta bort och söka länkar
  - F-004 – Inloggningsskydd för adminsidan
  - F-005 – Klickräkning utan personuppgifter
  - F-006 – Automatisk publicering från GitHub
  - Frågor: borttagning (papperskorg rek.), inloggningssätt (engångskod via e-post rek.), adress till adminsidan (`go.trythis.one/admin` rek.)
- **B** – standardmodell, medelnivå – Lägga till från iPhone – bygger på A
  - F-007 – Dela-menyn / Genvägar på iPhone
- **C** – standardmodell, medelnivå – Extrafinesser – bygger på A
  - F-008, F-009, F-010, F-011

## Klart

(inget ännu)
