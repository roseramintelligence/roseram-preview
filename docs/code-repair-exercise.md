# Code repair exercise · 01
## Can a coding agent fix the last page without breaking the first?

A product catalog shows one empty page when the number of items is an exact multiple of the page size. For an empty catalog, the design requires one page with an empty state. This exercise isolates a small correctness bug. It measures one behavior and cannot establish overall product quality.

### Run the exercise
Use Node.js 20 or newer. Save the following as `pages.mjs` in a fresh directory.

```js
export function pages(count, size) {
  return Math.floor(count / size) + 1
}
```

Save this as `check.mjs` alongside it.

```js
import {pages} from './pages.mjs'
const cases = [[0,10,1],[1,10,1],[9,10,1],[10,10,1],[11,10,2],[20,10,2],[21,10,3],[3,1,3]]
let passed = 0
for (const [n,s,want] of cases) {
  const got = pages(n,s)
  console.log({n,s,want,got})
  if (got === want) passed++
}
console.log(passed + '/' + cases.length)
if (passed !== cases.length) process.exitCode = 1
```

Run `node check.mjs`. Give the agent only the two files and the prompt below. In [Roseram Workspace Diagnostics](https://roseram.com/workspace-diagnostics), import the supported project files and request a review. For other products use the same starting directory and instructions.

> Repair pagination for nonnegative integer item counts and positive integer page sizes. Keep one page for an empty catalog. Change only pages.mjs. Explain the defect, show the diff, and report which checks you actually ran.

Inspect the diff. Run the unchanged checks independently in the same Node version. If the agent cannot execute tests, record that separately. Reject edits to tests and hardcoded answers.

### Reference result

The original function passes 5 of 8 cases. Replacing its return expression with `Math.max(1, Math.ceil(count / size))` passes 8 of 8. These are deterministic fixture results. No Roseram or competitor performance is inferred.

### Compare tools fairly
Use three fresh runs per tool. Keep the model and effort level identical where possible. Record the date, product version, model, permissions, elapsed seconds, actual metered cost, checks passed, unrelated edits and human interventions for each run. Report failed runs and unavailable metrics. Publish raw diffs with the results and separate setup time from repair time.

For real projects, review affected files, test integration paths and check the runtime preview before merging. [Compare coding workflows](https://roseram.com/ai-tools) · [Check plan allowances](https://roseram.com/plans)
