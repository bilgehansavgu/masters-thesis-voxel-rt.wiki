# How to write wiki pages

These rules keep the wiki easy to read and useful as a source for the thesis text.

## Structure

- **One topic per page, one section per idea.** A page covers a whole topic that a reader wants to understand at once, for example [The 2012 format](The-2012-Format). Each idea inside it is a `##` section. Do not make a new page for a single term: add a section to the page of its topic, and a line to the [Glossary](Glossary).
- **A new page only for a new topic.** Before you add a page, check that no existing page is the right home. The list of pages is on [Home](Home). Keep it at about 15 pages.
- **Each topic page starts the same way:** one paragraph that says what the page explains, a line "Thesis chapter: ...", and a line "On this page:" with links to its sections.
- **Decisions live on the page of their topic**, in a section `## Decisions` at the end. Each decision is a `###` section named `Decision: <short title>`. Add it also to the table "All decisions" on [Home](Home).
- **Results live on the page [Results](Results)**, one `##` section per step, newest first. Add a row to the table at the top of that page.
- **Lessons and papers** are sections on [Lessons](Lessons) and [Related work](Related-Work).

## Text

- **Define the term in the first sentence of its section.** The first sentence says what the thing is, without a comparison to everyday objects.
- **Link each term at its first use on a page.** Link to the section that explains it: `[run](The-2012-Format#run)`. Inside the same page: `[run](#run)`. GitHub makes the anchor from the heading: lowercase, spaces become `-`, punctuation is dropped. So keep headings short and plain, and check a link after you rename a heading.
- **Link to the code.** A section about the renderer links to the files that implement it, on the `main` branch: `https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/...`. If the code is not on `main` yet, say so at the top of the section.
- **Each result names its commit.** A number without a code version cannot go into the thesis ([decision](Measuring#decision-results-name-their-commit)).
- **Each decision names what we rejected, and why.** Use the template below.
- **Update the pages in the same work step as the code.** A step is not done while its pages are out of date.

## Decision template

```
### Decision: <short title>

Status: accepted | open | replaced by <link> · Date: YYYY-MM-DD

**Context.** What problem we had to solve.

**Decision.** What we chose.

**Rejected:**

- *Option.* Why we rejected it.

**Consequences:**

- What this makes easy, what it makes hard.
```

## Result template

```
## Step <n>: <short title>

Date: YYYY-MM-DD · Commit: <hash> · Machine: <GPU, driver>

### Setup
Scene, ray count, tracers, benchmark options.

### Numbers
Table.

### What it means
What the numbers show.

### What it does not show
What the numbers do not show, and why.
```
