# kstack repository template

Use **Use this template → Create a new repository** and copy only the default branch. The workflows assume `main`. GitHub copies files but leaves labels and rulesets behind.

## First pull request

1. In a clone of the new repository, create the labels before opening a PR. Run `for label in backend ios web ci; do gh label create "$label" --color 1D76DB; done`, then `for label in breaking-change ignore-for-release; do gh label create "$label" --color D93F0B; done`. The release notes sort on the last two.
2. Add each target with its executable test script, for example `ios/` with `scripts/test-ios.sh`. The same convention applies to `backend/` and `web/`. Include setup, tests and dead code checks in each script.
3. Check that PR labels match the folders changed. Once CI has reported, require the aggregate `ci` check on main. Missing directories skip their jobs. Until a target exists, green CI only verifies change selection.
4. Replace this README last, once the steps above are done. Keep the paragraph below on adding a target.

Changes under `api/` or shared tooling test every present target. When adding a target, update `.github/labeler.yml`, the CI path map, the jobs and the aggregate dependencies together.

See [kstack engineering](https://github.com/ky1ejs/kstack/tree/main/plugins/engineering) for repository settings, review gates and dependency updates.
