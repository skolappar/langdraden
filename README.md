# Längdraden

Längdraden is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://langdraden.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/langdraden

> Fem pinnar ska ställas i rad, kortast först, på sågbänken. Barnet drar en pinne i taget och en trappa ovanför visar hur mycket längre varje pinne är.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Matematik årskurs 1–3, Taluppfattning och tals användning: ”Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning.” (MA.1-3.1.1)
- Matematik årskurs 1–3, Geometri: ”Jämförelser och uppskattningar av storheter. Mätning av längd, massa, volym och tid med vanliga nutida och äldre måttenheter.” (MA.1-3.3.3)

## About this app

Fem pinnar står huller om buller på sågbänken. Ovanför finns en rad med fem streckade platser och
en gemensam grön startlinje. Barnet drar (eller trycker) en pinne i taget upp till raden — den
kortaste först — och när raden stämmer ritas en trappa ovanför topparna som visar hur mycket längre
varje pinne är.

Live: <https://spel.shipholm.dev/langdraden/> (appen ligger som undermapp till spel-hubben eftersom
kontot har 50 av 50 appar; repot `enzotown/langdraden` finns och appen får egen domän när en plats
blir ledig).

## Vad spelet tränar

Seriell ordning (seriation) och transitivitet — nästa steg efter `hittalangden`, där en sak
jämfördes mot ett givet mått. Här måste flera saker ordnas mot varandra, och en gemensam startlinje
gör att det är topparna som jämförs.

- Fyra rundor med olika längder: runda 1 har stora steg (2–6 enheter), runda 4 ojämna steg
  (1,5 · 2,1 · 2,4 · 3,4 · 4,6) så att barnet måste jämföra i stället för att gissa.
- Båda riktningarna godtas (kortast först eller längst först); trappan och rösten följer med.
- Ingen förlust: en rad som inte stämmer lämnar bara tillbaka de pinnar som ligger fel, resten står
  kvar. Efter två försök lyser den kortaste pinnen och rösten säger "Börja med den kortaste pinnen."
- Fest efter fyra stjärnor: pinnarna flyttas fritt och ett tryck säger hur pinnen är
  ("Kortast.", "Näst kortast.", "I mitten.", "Näst längst.", "Längst.").

## Rösten

14 meningar i `ljud/roster.txt`, genererade med `python3 verktyg/rost.py langdraden` (Shipholms
`speak`, röst `nst`, fart 0.9). Saknad mening blir tyst – ingen talsyntes som reserv.

## AI och integritet

Bilder, texter och röst skrevs och ritades när spelet byggdes — innehållet är AI-genererat vid
bygget, men inget skickas till AI när barnet spelar, inget barns data lämnar enheten och barnet kan
inte få ett oväntat svar. Se `larare.html` under "Bra att veta".

## Filer

`index.html`, `app.js` (allt i en fil), `kotten.js` (figuren), `sma-ljud.js`, `sw.js`
(cache-first, `kotten-langdraden-v1`), `manifest.webmanifest`, `icon-180.png`, `icon-512.png`,
`delningsbild.png`, `larare.html`, `ljud/`.

## Research

`ideer/research-2026-11-26-langdraden.md` — Clements & Sarama, Learning Trajectories
("Serial Orderer to 6+ (Length)", LT² 2025) och appstudien från Utah State om att ordna stavar
efter längd.

## Testkrok

`window.__lr` med `state()`, `start()`, `place(pinne, plats)`, `ratt()`, `tap(x,y)`, `spola(ms)`,
`trappKlar()`, `errs()`. Genomspelad med riktiga `PointerEvent` i 768×1024 och 1024×768.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
