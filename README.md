# Tech World

Both lines under the heading on this page are `<p>`, yet one is red and the other blue. After this lesson you can say which rule in the stylesheet reaches each line, and why `.highlight` beats `p` when both set a colour: its specificity is (0, 1, 0), and that is larger than (0, 0, 1).

Lesson 2 of 4 in Webbkursen, a short web course built from my first coursework pages. Live: [tech-world-zeta.vercel.app](https://tech-world-zeta.vercel.app/) · Svenska: [README.sv.md](README.sv.md)

## Selectors decide what a rule reaches

The page is a short Swedish advert for a technology programme: a heading, two lines of text, a photo and a link to the design and product development programme at NTI Gymnasiet in Helsingborg. All of its styling comes from one external file, `style.css`, loaded with `<link rel="stylesheet">`.

A rule reaches an element through its selector. An element selector such as `p` matches every paragraph. A class selector such as `.highlight` matches only the elements that carry the class, whatever their tag. When two rules that match the same element set the same property, the more specific selector wins, and a class counts for more than any number of element names. That is why the red line can share a tag with every other paragraph and still look different.

The stylesheet from 2023 had two rules, `.red-text { color: red; }` and `.blue-text { color: blue; }` (still in commit `a80a5a5`). The reworked `style.css` keeps element rules (`body`, `h1`, `p`, `img`, `a`) for the base and class rules (`.card`, `.highlight`, `.slogan`, `.cta`) for the exceptions. `.red-text` became `.highlight` and `.blue-text` became `.slogan`, names that stay true when the colours change, as they then did: both are lighter so they stay readable on the dark card.

## What the page asks of you

The lesson page lets you pick one of four rules from the stylesheet and see which lines of the card it hits. A checkbox strips the classes from the HTML; the class rules then hit nothing, and both lines fall back to the `p` rule. The task below it asks for a selector that hits "Förverkliga dina teknikdrömmar!" and nothing else in a three-element snippet. Too broad and it tells you how many extra elements you caught; exact, and the course bar marks the lesson as done.

`original.html` holds the reworked exercise with two tools beside it. The selector inspector lists the element and class rules from `style.css` that match whatever part of the card you hover, tab to or click, with the colour that results; a switch renames the classes so you can watch the class rules stop matching. The quiz frames five parts of the card in turn and asks which selector gives each its look. Finishing the quiz also marks the lesson as done.

Selektorverkstan (`workbench.html`) asks the next question: how does the browser decide what a selector matches at all? Type any selector and the browser's own `querySelectorAll` runs it against a sample document (`dokument.html`) built from the page's content. Matches are outlined in the document and in an element tree, and an invalid selector gets a plain message. Each compound part shows its specificity as (a, b, c), and a list of steps reads the selector from right to left, the way engines test it, counting the elements left after each part is added. Twelve levels then outline a set of elements and ask for a selector that selects exactly that set, from type and class selectors through the four combinators, attribute selectors, `:not()`, `:nth-child()` and `:has()`. An answer is right when its matches equal the targets, so any equivalent selector passes. Solved levels are saved in `localStorage`.

## How it is built

Plain HTML, CSS and JavaScript, with no build step.

- `index.html` is the lesson, with its demo and task in `lesson.js`. It shows `original.html` in a frame.
- `inspector.js` reads the rules of `style.css` through `document.styleSheets` and tests each selector with `element.matches()`. `quiz.js` runs the five questions.
- `workbench.js` runs the workbench and the levels. `specificity.js` computes (a, b, c) following [Selectors Level 4, section 15](https://www.w3.org/TR/selectors-4/#specificity-rules): `:is()`, `:not()` and `:has()` take their most specific argument, `:where()` counts zero, and `:nth-child(… of S)` is one pseudo-class plus `S`.
- `course.css` and `course.js` draw the course bar, the link to the next lesson and the motion button, byte-identical in all four lessons. Progress is stored in `localStorage` and carried between the lesson sites as `#done=` on the course links. Motion is on by default; the pause button turns it off and the choice is remembered.

The site is hosted on Vercel, and every push to `master` redeploys it.

## Run and test

```
git clone https://github.com/abdimannor/tech-world.git
cd tech-world
python3 -m http.server 8752
```

Then open http://127.0.0.1:8752/. The workbench reads the sample document from an iframe, which browsers block on `file://`, so the workbench only works when the folder is served.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

The Playwright suite runs in Chromium, Firefox and WebKit and starts its own server on port 8752. `npx playwright test --project=chromium` runs it in one browser. It checks that every page loads without console errors and passes axe-core, that the rule picker hits the right lines and the class checkbox empties them, that the task accepts only a selector for the blue line, that the workbench outlines the browser's own matches and rejects invalid selectors, that specificity comes out right for the Selectors 4 examples, that every level is solvable and accepts an equivalent selector, and that motion and the shared course files behave as in the other lessons. CI runs the same suite (`.github/workflows/test.yml`) and an HTML parse and local-link check (`check.yml`).

## The course

1. [Hello Web](https://github.com/abdimannor/hello-web): what an element means, apart from how it looks ([live](https://hello-web-kappa.vercel.app/))
2. Tech World: one external stylesheet, and why a class beats an element selector (this lesson)
3. [Link Lab](https://github.com/abdimannor/link-lab): the states of a link, and why their order decides the colour ([live](https://link-lab-flax.vercel.app/))
4. [Dress Code](https://github.com/abdimannor/dress-code): external, internal and inline CSS, and which rule wins the cascade ([live](https://dress-code-bay.vercel.app/))

Previous lesson: [1, Hello Web](https://github.com/abdimannor/hello-web) · Next lesson: [3, Link Lab](https://github.com/abdimannor/link-lab)

## License

MIT, see [LICENSE](LICENSE).
