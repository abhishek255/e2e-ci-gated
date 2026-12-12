# e2e-ci-gated

Rovara test fixture. Contains no real data.

A small Node project with a test. `.github/workflows/ci.yml` runs the tests on pull requests and on pushes to main. Branch protection on main requires the `test` status check and 1 approving review.

```
npm test
```

Node 22 (see `.nvmrc`).
This repository was changed by a task.
