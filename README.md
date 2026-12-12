# Duka till gästerna

Duka till gästerna is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://dukatillgasterna.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/dukatillgasterna

> Barnet ger varje gäst en tallrik, ett glas och en gaffel genom att dra sakerna från högar på bänken dit de hör. När alla platser är dukade kommer maten in. Övar ett-till-ett, antal och läge.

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
- Matematik årskurs 1–3, Taluppfattning och tals användning: ”Hur naturliga tal och enkla tal i bråkform används i elevnära situationer.” (MA.1-3.1.5)

## About this app

Tre gäster sitter bakom bordet och ska få var sin plats: en tallrik, ett glas och en gaffel.
Sakerna ligger i högar på bänken — precis så många som det behövs — och barnet drar (eller
trycker) en sak i taget dit den hör. När varje gäst har allt sitt kommer maten in, gästerna
säger tack och en stjärna flyger upp.

- **Mekanik:** ett-till-ett för en hel uppsättning per person (tre olika saker till varje gäst),
  plus att högarna räcker precis till alla — när högen är tom står det en bock där.
- **Rundor:** 3 gäster med tallrik, glas och gaffel → 4 gäster → 4 gäster med servetter → fest
  där allt får flyttas fritt på bordet.
- **Ingen förlust:** en sak som läggs på en full plats säger "oj, där finns redan en tallrik" och
  går tillbaka till högen. I festen kan inget tappas bort — det som släpps hamnar på bordet.
- **Röst:** 20 färdiga meningar i `ljud/` (Shipholms `speak`, röst `nst`, fart 0,9), med
  webbläsarens talsyntes som reserv. All text skrevs när spelet byggdes; inget skickas till AI
  när barnet spelar.

## Filer

`index.html`, `app.js` (allt i en fil), `kotten.js` (figuren), `sma-ljud.js` (tyst pet när appen
annars är tyst), `ljud/` (mp3 + `lines.js` + `rosten.js`), `sw.js` (offline efter första besöket),
`manifest.webmanifest`, ikoner och `delningsbild.png` (1200×630), `larare.html`.

## Testat

Genomspelat i webbläsaren med riktiga PointerEvent i 1024×768 och 768×1024: drag och tryck-tryck,
fel plats (vänligt nej, ingen förändring), tre rundor till fest, fri lek med flyttade saker,
noll JS-fel och röststatus utan uppspelningsfel.

## Källor

Tirosh, Tsamir, Levenson & Barkai (2020), "Setting the table with toddlers: a playful context for
engaging in one-to-one correspondence", *ZDM Mathematics Education* 52, 717–728 — barns svårighet
sitter i placeringen och i vad som blir över; båda görs synliga här.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
