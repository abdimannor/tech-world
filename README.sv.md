# Tech World

Båda raderna under rubriken på den här sidan är `<p>`, men den ena är röd och den andra blå. Efter lektionen kan du säga vilken regel i stilmallen som når varje rad, och varför `.highlight` vinner över `p` när båda sätter en färg: dess specificitet är (0, 1, 0), och det är mer än (0, 0, 1).

Lektion 2 av 4 i Webbkursen, en kort webbkurs byggd på mina första kursuppgifter. Live: [tech-world-zeta.vercel.app](https://tech-world-zeta.vercel.app/) · English: [README.md](README.md)

## Selektorn avgör vad en regel når

Sidan är en kort reklamsida för ett teknikprogram: en rubrik, två rader text, ett foto och en länk till programmet Design och produktutveckling på NTI Gymnasiet i Helsingborg. All stil kommer från en extern fil, `style.css`, som laddas med `<link rel="stylesheet">`.

En regel når ett element genom sin selektor. En elementselektor som `p` träffar alla stycken. En klasselektor som `.highlight` träffar bara element som har klassen, oavsett tagg. När två regler som träffar samma element sätter samma egenskap vinner den mest specifika selektorn, och en klass väger tyngre än hur många elementnamn som helst. Därför kan den röda raden ha samma tagg som alla andra stycken och ändå se annorlunda ut.

Stilmallen från 2023 hade två regler, `.red-text { color: red; }` och `.blue-text { color: blue; }` (finns kvar i commit `a80a5a5`). Den omarbetade `style.css` har elementregler (`body`, `h1`, `p`, `img`, `a`) för grunden och klassregler (`.card`, `.highlight`, `.slogan`, `.cta`) för undantagen. `.red-text` blev `.highlight` och `.blue-text` blev `.slogan`, namn som stämmer även när färgerna byts, vilket de sedan gjorde: båda är ljusare för att synas på det mörka kortet.

## Vad sidan ber dig göra

På lektionssidan väljer du en av fyra regler ur stilmallen och ser vilka rader på kortet den träffar. En kryssruta tar bort klasserna ur HTML-koden; då träffar klassreglerna ingenting och båda raderna faller tillbaka på regeln för `p`. Uppgiften under ber om en selektor som träffar "Förverkliga dina teknikdrömmar!" och inget annat i ett utdrag med tre element. Är den för bred får du veta hur många element för mycket den tog. Träffar den exakt markeras lektionen som klar i kursraden.

`original.html` har den omarbetade övningen med två verktyg bredvid. Selektorinspektören listar de element- och klassregler i `style.css` som träffar den del av kortet du hovrar över, tabbar till eller klickar på, och vilken färg det blir. En kryssruta byter namn på klasserna så att du ser klassreglerna sluta träffa. Quizet ramar in fem delar av kortet i tur och ordning och frågar vilken selektor som ger var och en dess utseende. Quizet är på engelska. Även det markerar lektionen som klar när du gått igenom det.

Selektorverkstan (`workbench.html`) tar nästa fråga: hur avgör webbläsaren över huvud taget vad en selektor träffar? Skriv vilken selektor som helst, så kör webbläsarens egen `querySelectorAll` den mot ett exempeldokument (`dokument.html`) byggt av sidans innehåll. Träffarna markeras i dokumentet och i ett elementträd, och en ogiltig selektor ger ett tydligt meddelande. Varje sammansatt del visar sin specificitet som (a, b, c), och en lista med steg läser selektorn från höger till vänster, som motorerna prövar den, och räknar hur många element som är kvar när varje del läggs till. Sedan kommer tolv nivåer. Varje nivå ramar in en mängd element och ber om en selektor som väljer exakt den mängden, från typ- och klasselektorer via de fyra kombinatorerna och attributselektorer till `:not()`, `:nth-child()` och `:has()`. Ett svar är rätt när träffarna är samma som målen, så alla likvärdiga selektorer godkänns. Lösta nivåer sparas i `localStorage`.

## Hur sidan är byggd

Ren HTML, CSS och JavaScript, utan byggsteg.

- `index.html` är lektionen, med demo och uppgift i `lesson.js`. Den visar `original.html` i en ram.
- `inspector.js` läser reglerna i `style.css` via `document.styleSheets` och prövar varje selektor med `element.matches()`. `quiz.js` kör de fem frågorna.
- `workbench.js` sköter verkstan och nivåerna. `specificity.js` räknar (a, b, c) enligt [Selectors Level 4, avsnitt 15](https://www.w3.org/TR/selectors-4/#specificity-rules): `:is()`, `:not()` och `:has()` tar sitt mest specifika argument, `:where()` räknas som noll och `:nth-child(… of S)` är en pseudoklass plus `S`.
- `course.css` och `course.js` ritar kursraden, länken till nästa lektion och rörelseknappen, byte för byte lika i alla fyra lektioner. Framstegen sparas i `localStorage` och följer med mellan lektionssajterna som `#done=` på kurslänkarna. Rörelse är på från början; pausknappen stänger av den och valet sparas.

Sajten ligger på Vercel och byggs om vid varje push till `master`.

## Köra och testa

```
git clone https://github.com/abdimannor/tech-world.git
cd tech-world
python3 -m http.server 8752
```

Öppna sedan http://127.0.0.1:8752/. Verkstan läser exempeldokumentet ur en iframe, vilket webbläsare blockerar från `file://`, så verkstan fungerar bara när mappen serveras.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

Playwright-sviten körs i Chromium, Firefox och WebKit och startar en egen server på port 8752. `npx playwright test --project=chromium` kör den i en enda webbläsare. Den kontrollerar att varje sida laddar utan konsolfel och klarar axe-core, att regelväljaren träffar rätt rader och att kryssrutan för klasserna tömmer dem, att uppgiften bara godkänner en selektor för den blå raden, att verkstan markerar webbläsarens träffar och avvisar ogiltiga selektorer, att specificiteten blir rätt för exemplen i Selectors 4, att varje nivå går att lösa och godkänner en likvärdig selektor, och att rörelseknappen och de gemensamma kursfilerna fungerar som i de andra lektionerna. CI kör samma svit (`.github/workflows/test.yml`) och en kontroll av HTML och lokala länkar (`check.yml`).

## Kursen

1. [Hello Web](https://github.com/abdimannor/hello-web): vad ett element betyder, oberoende av hur det ser ut ([live](https://hello-web-kappa.vercel.app/))
2. Tech World: en extern stilmall, och varför en klass slår en elementselektor (den här lektionen)
3. [Link Lab](https://github.com/abdimannor/link-lab): länkens tillstånd, och varför ordningen avgör färgen ([live](https://link-lab-flax.vercel.app/))
4. [Dress Code](https://github.com/abdimannor/dress-code): extern, intern och inline-CSS, och vilken regel som vinner kaskaden ([live](https://dress-code-bay.vercel.app/))

Föregående lektion: [1, Hello Web](https://github.com/abdimannor/hello-web) · Nästa lektion: [3, Link Lab](https://github.com/abdimannor/link-lab)

## Licens

MIT, se [LICENSE](LICENSE).
