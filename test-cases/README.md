# Writing a test case

These Markdown files are the test cases for this repository. Each case describes what a person does and what they see. Every change is reviewed through a pull request before it lands on `main`.

## Layout

The path `test-cases/<area>/<page>/<name>.md` is the case identity. `<area>` is the product menu section, `<page>` is the link under it, and `<name>` is the expected result: what a person sees. `<name>` does not start with "should". Use lowercase kebab-case. `test-cases/README.md` is this guide, not a test case.

## Frontmatter

```yaml
---
title: Area → Page → Name
issues: [12]
verification: AUTOMATED
playwright:
---
```

`title` names the area, the page, and the name. `issues` lists the GitHub issue numbers this test case covers. `verification` is `AUTOMATED` OR `MANUAL`. Use `MANUAL` when a person can see the result but a browser test cannot check it reliably. `playwright` stays empty until an automated test file exists, and then it names that file.

## Body

Use these lines, in this order. Each step is one action. Each expected result is one thing the person sees. Omit **STEPS** only when the case observes something that is already on screen.

```markdown
**PRECONDITIONS:**

1. ...

**STEPS:**

1. ...

**EXPECTED RESULTS:**

1. ...

**NOTES:**
...
```

## Rules

- Describe what a person does and what they see. Do not mention selectors, code, or how the screen is built.
- Put exact on-screen text in quotes, in the English wording the product shows.
- Do not put credentials in a case.
- Keep the case that already covers the behaviour, and update it. Add a file for behaviour that no case covers. When a case no longer applies, remove that file.
- Copy an expected result from the issue or from an existing case. When the issue does not state the result, leave it as a question for the issue writer.
