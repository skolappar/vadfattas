# Vad fattas i raden?

Vad fattas i raden? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vadfattas.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vadfattas

> Kotten lägger en rad i ett mönster — äpple, svamp, äpple, svamp. En filt läggs över, en sak i mitten försvinner, och du får lägga tillbaka den som fattas. Övar mönster, arbetsminne och att tänka efter.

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

- Matematik årskurs 1–3, Algebra: ”Enkla mönster i talföljder och enkla geometriska mönster samt hur de konstrueras, beskrivs och uttrycks.” (MA.1-3.2.3)
- Svenska årskurs 1–3, Språkbruk: ”Ord och begrepp för att på ett varierat sätt uttrycka känslor, kunskaper och åsikter.” (SV.1-3.4.2)

## About this app

Kotten lägger en rad med saker på hyllan i ett mönster — äpple, svamp, äpple, svamp …
En filt läggs över raden, en sak i **mitten** av raden försvinner, och när filten dras
undan får barnet lägga tillbaka rätt sak från brickan med tre kort.

- Live: https://vadfattas.shipholm.dev
- Ålder: 4–7 år. Ingen läsning krävs — rösten frågar, bilderna svarar.
- Sex rader per lek: AB (2 varianter), AAB, AB (längre rad), ABC (2 varianter). Sedan fest.
- Ingen förlust, inga minuspoäng. Fel svar ger ett vänligt nej, och efter två försök lyser
  rätt kort.

## Vad det tränar

Upprepade mönster (AB, AAB, ABC) är grunden för senare algebraiskt tänkande: att hitta
enheten som upprepas och använda den för att förutsäga vad som ska stå på en plats.
Gapet ligger medvetet i mitten av raden (svårare än i slutet, eftersom barnet måste läsa
både det som kommer före och efter) och raden döljs en kort stund, så arbetsminnet får
bära mönstret också. De två första ronderna visar en liten klammer under mönstrets enhet.

## AI i appen

Innehållet (meningarna Kotten säger, mönstren och upplägget) är skrivet av en AI när
spelet byggdes och ligger färdigt som data i appen. **Inget skickas till AI när barnet
spelar**, inget barns data lämnar enheten och barnet kan inte få ett oväntat svar.
Rösterna är förinspelade filer som ligger i appen.

## Teknik

En sida, ingen server, inga beroenden. `index.html` + `app.js` (canvas), `kotten.js`
(figuren), `ljud/` (förinspelad svensk röst), `sw.js` (offline) och
`manifest.webmanifest` (hemskärm). Allt ritas i canvas — inga emoji, inga externa bilder.

Testkrok: `window.__vr` med `state()`, `start()`, `snabb()`, `tillGissar()`,
`tillTom(i)`, `fest()` och `errs()`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
