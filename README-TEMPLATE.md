<!-- Copy this file to README.md and fill in every {{place}}. Comments never show on the page; delete them when you are done.
     Plain, short English. No praise. Nothing that was not tried is called working. -->

<!-- Always. The banner is docs/banner.svg: the name as text, on its own background, so that it reads on GitHub's
     light and dark page. No outside font, file or script in it. The alt text is the name. -->
<h1 align="center">
  <img src="docs/banner.svg" alt="{{Project name}}" width="560">
</h1>

<!-- Always. Under 120 characters, word for word the GitHub description. Do not say it again in the frame below. -->
<h4 align="center">{{What it does, and for whom.}}</h4>

<!-- Always three badges. The first two read the repository, so they work for a public one with a LICENSE file that
     GitHub knows. Private repository, or "All rights reserved": use fixed text for all three, like the third.
     Fixed text: a space is %20, a dash is two dashes. -->
<p align="center">
  <img src="https://img.shields.io/github/last-commit/{{owner}}/{{repo}}?style=flat-square" alt="Last commit">
  <img src="https://img.shields.io/github/license/{{owner}}/{{repo}}?style=flat-square&amp;label=licence&amp;color=blue" alt="Licence: {{MIT}}">
  <img src="https://img.shields.io/badge/{{runs%20on}}-{{platform}}-555?style=flat-square" alt="{{Runs on platform}}">
</p>

<!-- Always. One link for each ## section that exists, in the order of the page. A link may be shorter than its heading.
     Ten short links still fit one line on a computer. The &nbsp; keeps a dot from starting a line on a phone. -->
<p align="center">
  <a href="#status">Status</a>&nbsp;•
  <a href="#install">Install</a>&nbsp;•
  <a href="#use">Use</a>&nbsp;•
  <a href="#features">Features</a>&nbsp;•
  <a href="#limits">Limits</a>&nbsp;•
  <a href="#how-it-is-built">How it is built</a>&nbsp;•
  <a href="#tests">Tests</a>&nbsp;•
  <a href="#docs">Docs</a>&nbsp;•
  <a href="#licence">Licence</a>
</p>

---

<!-- Always. Two or three sentences and one picture or GIF. Keep the empty lines: without them GitHub shows the ** as text.
     A wide picture works best; a tall one pushes Status off the first screen. -->
<table><tr><td>

**{{Project name}}** {{does what, how, and what is different about it}}.

<img src="docs/{{preview.png}}" width="100%" alt="{{What the picture shows}}">
<p align="right"><sub>{{Caption. Say so when the data in the picture is not real.}}</sub></p>

</td></tr></table>

<!-- The sections. Leave out one that would be empty. Use the project's own word when it is clearer than the one here,
     such as Start for Install, or The games for Features; then change the link above too. When you shorten an old README,
     keep the headings that other pages link to, and move long parts word for word to docs/. -->

## Status

<!-- Always. Live, Working or Paused, in bold. Then where to get it: the store link, the package, or that nothing is
     released. Then the one thing that was really tried, with its date. -->

## Install

<!-- Projects you run yourself. Numbered steps: what is needed, the commands, what to press first.
     One note for what people miss. A website has "Live at {{link}}" under Status instead. -->

1. {{What is needed, with versions.}}
2. {{Get it and start it:}}

   ```sh
   {{commands}}
   ```

> [!NOTE]
> {{The one thing people miss.}}

## Updating

<!-- Only when a new version needs something else than the last step of Install. One or two lines. -->

## Use

<!-- Tools, plugins, libraries: the smallest working example. Apps: what to press first. Also what to do when something
     goes wrong. Several jobs, such as adding it to another program or connecting an account, may be a section each. -->

## Features

<!-- Apps, tools, plugins. One row and one sentence for each. Long rules and settings go to docs/. -->

| {{Feature}} | What it does |
|---|---|
| **{{Name}}** | {{One sentence.}} |

## Limits

<!-- Always. What it does not do, and what has not been tried for real. -->

## How it is built

<!-- Always. The stack in one line, then three to five decisions that matter, how it keeps data and secrets safe,
     and the folder map when somebody may change the code. Lines in the map under 90 characters, or a computer cuts them off. -->

## Tests

<!-- Code projects. The command, what the tests cover, and what a test run or a start touches on the computer. -->

## Docs

<!-- Only when there are files in docs/. One line for each file: the link, and what is in it. CONTRIBUTING.md too. -->

- [{{Title}}](docs/{{file}}.md): {{what is in it}}.

## Licence

<!-- Always. The same licence as the LICENSE file. -->

{{[MIT](LICENSE), or: All rights reserved.}}

Part of [appDaddy Studios](https://www.appdaddystudios.com)
