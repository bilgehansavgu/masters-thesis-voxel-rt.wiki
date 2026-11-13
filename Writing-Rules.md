# How to write wiki pages

These rules keep the wiki useful as a source for the thesis text.

- **One idea per page.** If a page explains two ideas, split it.
- **Link each term at its first use on a page.** Use a normal Markdown link: `[Brick](Brick)`. The page name is the file name without `.md`.
- **Define the term in the first sentence.** The first sentence says what the thing is, without a comparison to everyday objects.
- **Link to the code.** A renderer page links to the files that implement it, on the `main` branch.
- **Each result names its commit.** A number without a code version cannot go into the thesis. See [Each results file names its commit](Decision-Results-Name-Commit).
- **Each decision names what we rejected, and why.** Use the template below.
- **Update the pages in the same work step as the code.** A step is not done while its pages are out of date.

## Page name prefixes

| Prefix | Use |
|---|---|
| none | concepts and renderer pages |
| `Decision-` | a design decision |
| `Result-` | a measurement |
| `Lesson-` | a bug or surprise |
| `Paper-` | a paper |

## Decision template

```
# Decision: <short title>

Status: accepted | open | replaced by <link>
Date: YYYY-MM-DD

## Context
What problem we had to solve.

## Decision
What we chose.

## Rejected options
Each option and why we rejected it.

## Consequences
What this makes easy, what it makes hard.
```

## Result template

```
# Result: <short title>

Date: YYYY-MM-DD · Commit: <hash> · Machine: <GPU, driver>

## Setup
Scene, ray count, tracers, benchmark options.

## Numbers
Table.

## What it means
What the numbers show, and what they do not show.
```
