# Contributing

Thanks for helping other data engineers prepare. There are three ways to help:

1. **Suggest a question** you were asked or think should be covered.
2. **Share an interview experience** you had, or point to one shared publicly.
3. **Report a mistake** in an answer.

Use the [issue forms](https://github.com/darunnatarajan/darunz-de-interview-prep/issues/new/choose) for all three. Every suggestion is reviewed before it is added.

## How questions are stored

- One question = one file in `questions/<topic>/`, named `<id>-<short-slug>.md`, for example `questions/sql/sql-0001-second-highest-salary-per-department.md`.
- The file starts with front matter tags. Copy `templates/question.md` to start.
- A question is written **once**. If it is also asked for another role, level or company, add the tag to the same file instead of copying it.
- Tag values must exist in `tags.yml`. To add a new company, role or platform, add it to `tags.yml` first.
- After adding or changing files, run:

  ```bash
  pip install -r requirements.txt
  python scripts/build_indexes.py
  ```

  This checks every tag and rebuilds the `by-*` pages, `docs/TAGS.md` and the counts in the README. The GitHub check runs the same script with `--check` on every push and pull request, and fails if a tag is wrong or a page is out of date.

## How experiences are stored

- One experience = one file in `experiences/<company>/`, named `<yyyy-mm>-<company>-<role-short>-<nn>.md`. Copy `templates/experience.md` to start.
- For every question asked in it, link the matching question file, or write a new one. Then add the experience id to that question's `seen_in` list and the company to its `companies` list.

## Sourcing rules

These keep the repo honest, useful and fair to the people whose experiences it uses.

- **Write everything in your own words.** Do not copy text from paywalled sites, other repos, courses, books, AmbitionBox, Glassdoor or LinkedIn posts. The facts of an interview (company, role, rounds, what was asked) can be recorded; the author's own writing cannot be copied.
- **Answers are always written fresh**, even when a post or review includes one.
- **Collect by hand, never with scraping tools or bots.** LinkedIn and the review portals do not allow unauthorized scraping.
- **Credit with a link, not a name.** Link to the public post or review. Add a person's name only if they agree to be credited.
- **Nothing confidential.** No questions from tests marked confidential or under NDA, no leaked papers, and nothing from anyone's employer or clients.
- **Mark the source.** Every question and experience has a `source_type`, and experiences have a `date`, so readers can judge how recent and reliable it is.
- **Check platform facts against official docs.** Cloud services change often; link the doc you used and update the `updated` date when you revise an answer.

## Writing style

- Plain English, short sentences.
- The 30-second answer is what a candidate would say out loud.
- Code must run. Show the output for SQL and PySpark where it helps.
- Use Indian context in examples where it fits (INR, Indian cities, UPI), like the rest of the Darunz material.

---

**Darunz** · Darun N · Chennai
