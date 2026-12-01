# sAIfer Lab beamer template

Beamer template of the [sAIfer Lab](https://saiferlab.ai) (University of Cagliari):
16:9 slides with the lab colors, title slide with the UniCA and lab logos, footer,
and shared styles for diagrams and code listings.

- `saiferlab.tex` – the template (a preamble fragment to `\input`)
- `figures/` – logos used by the title slide and the footer
- `example.tex` – minimal deck showing what the template provides

## Use it in a slide repository

Add this repository as a git submodule named `template`, next to your `.tex` files:

```sh
git submodule add <url-of-this-repo> template
```

```latex
\documentclass[aspectratio=169]{beamer}
\usepackage[english]{babel}   % optional, load it before the template
\input{template/saiferlab}
% ... your own macros ...
\begin{document}
\saifertitle{Title}{Author}{Affiliation}{Event, date}
...
\end{document}
```

If the template is checked out elsewhere, say where before loading it
(with a trailing slash): `\newcommand{\saiferdir}{path/to/template/}`.

After cloning a repository that uses the template: `git submodule update --init`.
To move to the latest template version: `git submodule update --remote template`,
then commit the updated pointer.

## What it provides

| | |
|---|---|
| `\saifertitle{title}{name}{affiliation}{date, place}` | title slide |
| `\sectionframe{small line}{big line}` | section divider slide |
| `fitcontent` environment | scales the frame body down when it overflows the slide |
| `\code{...}` | inline code |
| colors | `saifer`, `saifergrey`, `accentblue`, `accentorange`, `accentgreen`, `accentred`, `accentviolet` (blue/orange/green/red also as `...light`) |
| TikZ styles | `box`, `obox`, `gbox`, `rbox`, `wbox`, `arr`, `darr`, `lbl` |
| listings | default look for `lstlisting`; language definitions are up to you |

Keep course- or talk-specific macros in your own preamble, so that this repository
only holds what all the lab's slides share.

## Try it

```sh
latexmk -pdf example.tex
```
