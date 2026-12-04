---
title: "Learning for the Croatian Skipper B Exam by Building a Study Site"
published: false
description: "How preparing for the Croatian Skipper B exam became a free study site in three languages, with interactive charts and tests for selected domain facts."
tags: typescript, react, i18n, testing
cover_image: https://luka-engels.de/images/writing/croatian-skipper-licence-cover.png
canonical_url: https://luka-engels.de/writing/croatian-skipper-licence/
---

This autumn I prepared for the exam for the Croatian boat skipper licence, category B (Voditelj brodice B kategorije).

The study material is mostly regulation text. Rules about lights, arcs, buoys and who gives way are spatial, and I found them hard to learn from paragraphs alone. So instead of reading the same pages again, I learned each topic by building it: a diagram for every rule, a trainer where a rule had to become a reflex, a practice chart where I needed to work with dividers. Building a lights trainer forces you to know exactly which lights a towing vessel shows from astern. If I could not draw it, I did not know it yet.

It worked. In November 2026 I passed an oral exam at a harbour master's office, in front of three examiners. I was asked to read a position off a chart with dividers, to explain depth markings and the blue and white shading near the coast, to name an isolated danger mark and the cardinal marks, to say which vessel shows a flashing yellow light (an air cushion vessel), and to explain which vessel must give way in three encounters: two power driven vessels, a sailing vessel and a power driven vessel, a fishing vessel and a sailing vessel. Every one of those I had drawn at least once.

What helped me should help the next person too, so I opened the study aid to everyone. It is free, in Croatian, English and German, with no accounts and no tracking.

> **The site is live at [skipper.luka-engels.de](https://skipper.luka-engels.de/).** Open it in English, [Croatian](https://skipper.luka-engels.de/hr/) or [German](https://skipper.luka-engels.de/de/) and start studying. The source code is on [GitHub](https://github.com/srnux/skipper-b).

This is an independent study aid, not official exam material. The questions below describe my experience, not a guaranteed syllabus. Confirm the current exam requirements and the scope of the licence with the harbour master's office where you plan to take it.

## What is on it

Sixteen topics on ten pages, from the parts of a boat to Adriatic winds. Every rule gets a picture and every picture gets a sentence. The parts that carry the most weight are interactive:

| Component                 | What you do with it                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Scenario player           | Nine collision situations. Click the boats in the order they pass. A wrong click explains why.              |
| Lights trainer            | A vessel at night from ahead, astern or either side. Pick what it is and who gives way. A day mode with shapes. |
| Light character simulator | Twelve light characters drawn as light and dark strips, plus a lamp that blinks any of them in real time.  |
| Buoy cards                | Ten types of buoyage mark used in region A, drawn from bands and topmarks. |
| Course conversion         | True, magnetic and compass north drawn live from your numbers, with every step of the sum beside it.       |
| Chart workbench           | Four practice charts with pan and zoom. Read and plot positions, course and distance, a fix from two bearings, dead reckoning, and tasks that check your answer. |
| Quiz                      | 49 questions with an explanation after each answer.                                                         |

Progress is a "mark as learned" button per topic, stored in the browser and nowhere else. Topics that came up at my exam carry a badge.

## From study aid to public site

While I was learning, the whole thing was one HyperText Markup Language (HTML) file of about 1,950 lines that grew in a single conversation, topic by topic, as I worked through the material. It did its job for me, but its structure was whatever the next question had needed, and it was in one language.

To share it with other learners, I wrote a handoff folder instead of a prompt:

| File                      | What it holds                                                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| `SPEC.md`                 | Audience, the 16 topics, every interactive component with the prototype functions that implement it, data models, acceptance criteria |
| `DOMAIN_RULES.md`         | Facts checked against sources or corrected during review. "Regressions here are content bugs."  |
| `OPEN_QUESTIONS.md`       | Decisions only I could make: domain, URL scheme, routes, who reviews the translations           |
| `glossary.json`           | Croatian, English and German nautical terms, with the uncertain ones marked                    |
| `KICKOFF.md`              | The first prompt for Claude Code: read these files, ask the open questions, then work in seven steps and stop for review after each |

The seven steps were: answer the open questions, plan the layout, scaffold with one finished topic in Croatian, port the remaining topics, port the chart generator and the workbench, add English and German, then legal pages, sitemap and an accessibility pass. The first commit landed on 30 November, the site went live on 3 December.

The prototype stayed in the repo as the reference for content and behaviour until every topic was ported. The spec says so plainly: its content, its interactions and its corrections carry over, its structure does not.

## Facts that were wrong once

The most valuable file in the handoff is `DOMAIN_RULES.md`, because the prototype got things wrong and I caught them while studying. Three examples:

- A **sailing vessel under engine** first showed a single white light. Using the engine makes it a power driven vessel for the navigation rules. The example needed the appropriate power driven vessel lights and, by day, a cone with its apex down. The precise light arrangement also depends on the vessel's size.
- **Mediterranean mooring** first had the mooring line picked up at the bow with a boathook and tightened before the stern lines. For the stern-to berth in this exercise, the intended sequence was: stern lines first and slack, then the lazy line from the quay, led forward outside the fenders to the bow cleat, and only then the stern lines tightened.
- The **stand-on vessel** cannot simply wait for a collision when the give-way vessel fails to act. The prototype needed to reflect its duty to act when the other vessel alone can no longer prevent a collision. A manoeuvre that works in one crossing scenario is not a universal instruction to turn to starboard or never turn to port. The relevant provisions are Rules 17 and 34 of the [International Regulations for Preventing Collisions at Sea](https://www.navcen.uscg.gov/sites/default/files/pdf/navRules/navrules.pdf).

A correction that lives in a comment or a prompt survives exactly until someone rewrites the paragraph. So the rule in the repository is that a test that pins a fact beats a comment. The following excerpt checks selected numbers and the number of mooring steps in every language:

```ts
describe.each(Object.entries(dictionaries))('domain facts in %s', (_lang, m) => {
  it('emergency channels and numbers', () => {
    has(m.safety.numbers.items.join(' '), 16, 70, 195, 112);
  });

  it('anchoring scope and the Mediterranean mooring order', () => {
    has(m.seamanship.anchoring.chain, 3, 5);
    has(m.seamanship.anchoring.rope, 5, 7);
    expect(m.seamanship.mooring.steps).toHaveLength(5);
  });
});
```

These are regression checks, not proof that the explanation is correct. Finding the expected numbers does not verify their meaning, and counting five steps does not verify their order. The mooring sequence still needs a review of the actual instructions.

Other checks cover the data: light arcs of 225, 112.5 and 135 degrees, the topmarks of the cardinal marks, the speed limits at 150 and 300 metres from the shore. These checks can catch changes to the values they assert. They cannot establish that the source rule is correct or still current.

## Practice charts that come out the same every time

To keep the exercises reproducible and independent of chart licensing, the site uses four purpose-built practice charts: fictional islands, soundings, lights, buoys, a submarine cable, a leading line, a compass rose with variation. These fictional charts are for study, not navigation. The cover of this article is a crop of one of them.

In the prototype a set of Python scripts drew those charts, placing coastlines and soundings with Python's seeded random generator. The new repo runs no Python, so the generator was ported to TypeScript. The catch is that a port with a different random generator draws different islands, and every chart task, every crop in the theory text and every georeferenced light position depends on where things are.

So the port includes `PyRandom`, a reimplementation of CPython's `random.Random`: the Mersenne Twister with Python's seeding, and `random()` built from two 32 bit outputs the way CPython does it. The same seeds give the same islands, light positions and soundings. Depth contours, which the Python version made by buffering the land with shapely, use `clipper-lib` for polygon offsetting. A test checks that the charts the generator writes and the georeference data the workbench uses agree, so a chart cannot drift away from the tasks set on it.

Labels come from the dictionaries, so each language gets its own chart files with the soundings in the same places.

## Three languages, two notations

Croatian is the source. English and German were translated from it using the glossary, and every term the translation was unsure of carries a `// REVIEW(<lang>)` comment on the line above. There were about ninety. `pnpm review` lists them, I confirm or correct each one, and the comment goes. Guessing silently was not allowed.

The harder part is that Croatian charts use their own notation for light characters. The south cardinal mark's light is `B K Bl (6) + D Bl 15s` on a Croatian chart and `Q(6)+LFl 15s` on an international one. A visitor on the Croatian pages needs the first, everyone else the second.

The data stores the Croatian form only. A parser turns it into a structure, and two formatters write it back out:

| Croatian notation      | International notation | Meaning                                            |
| ---------------------- | ---------------------- | -------------------------------------------------- |
| `B K Bl (6) + D Bl 15s` | `Q(6)+LFl 15s`        | South cardinal: six quick flashes and a long flash |
| `BC Bl 4s 18m 8/5M`    | `Fl WR 4s 18m 8/5M`    | Sectored light, white and red                      |
| `Pm Bl Ž/P 3s`         | `Al.Fl YBu 3s`         | Emergency wreck mark, yellow and blue alternating  |

The same structure drives the light and dark strips, the blinking lamp and a description in words. A test parses every formatted Croatian string again and checks that it gives back the same structure, so the notation cannot drift between the chart, the table and the simulator.

All three languages are typed against one `Messages` interface, so a key missing in any language fails the type check.

## Readable without JavaScript

The study site uses React 19, Vite and Tailwind, prerendered so that every page in every language is complete HTML before any script runs. A search engine, a screen reader or a visitor on a slow connection on the quay gets the whole text. Interactive parts render a readable static version first and enhance after hydration. The buoy cards show drawing and description side by side until JavaScript takes over.

Prerendering brings its own rules. No `window` or `localStorage` during render. Content that toggles stays in the Document Object Model (DOM), with a `hidden` class when collapsed. Presence in the HTML does not make hidden content accessible to a screen reader, so the initial static view still needs to expose the useful content. No `Math.random()` or `Date` in render, and Scalable Vector Graphics (SVG) ids must be deterministic. The one place the date matters is magnetic variation, which a chart gives for a base year with an annual change: the prerender uses the build year, and the page switches to the visitor's year after hydration.

There are no requests to other origins at runtime and fonts are self hosted. The reported mobile Lighthouse runs scored 100 for accessibility, best practices and search engine optimisation, and 92 to 98 for performance depending on the page. Those scores do not replace manual accessibility checks. A build test also checks for skipped heading levels.

## Rules I write by, enforced the same way

I keep a few editorial rules in everything I publish: no semicolons, no dashes in prose, and every abbreviation written out on first use. On a site where the content is the product, some of those rules are tested too. `editorial.test.ts` walks every string in every dictionary and fails on a semicolon, an en or em dash, an empty string or a doubled space.

That is the pattern across the whole project, the same one as in [Catching AI Workflow Failures with Executable Playbooks](https://luka-engels.de/writing/gates-not-prompts/): what matters goes into a check that runs, not a sentence that asks.

## Using it

If you are preparing for the category B exam, open [skipper.luka-engels.de](https://skipper.luka-engels.de/) and start on the home page, which has the study plan, and spend most of your time on collision avoidance, lights and buoyage. Those carried most of my oral exam. Use the chart workbench to practise positions, courses and distances, then practise with a printed chart and dividers too.

If you find a mistake, [open an issue](https://github.com/srnux/skipper-b/issues). The domain rules file exists because a reader of the prototype, me, kept finding them.
