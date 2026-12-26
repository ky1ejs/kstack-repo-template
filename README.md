# kstack repository template

Use **Use this template → Create a new repository** and copy only the default branch. The workflows assume `main`. GitHub copies files but leaves labels and rulesets behind.

The template assumes no stack. It names no app, service or platform: each repo lists its own targets in `.github/targets.json`, and the workflows read that file.

## First pull request

1. In a clone of the new repository, create the `ci` label before opening a PR: `gh label create ci --color 1D76DB`.
2. Replace this README and add the first target's code. In the same PR, add its entry to `.github/targets.json`:

   ```json
   {
     "targets": [
       {
         "name": "app",
         "paths": ["src/", "tests/"],
         "runs-on": "ubuntu-latest",
         "test": "scripts/test-app.sh",
         "dead-code": "scripts/dead-code-app.sh"
       }
     ],
     "shared": [],
     "ignored": []
   }
   ```

   `test` is one command that sets up, builds and tests the target. `dead-code` is one command that fails on dead code in it. The header of `.github/scripts/affected.sh` has the rest of the format.
3. Run `.github/scripts/affected.sh --labeler > .github/labeler.yml` and commit the result. Create a label named after the target: `gh label create app --color 1D76DB`.
4. Once CI has reported, require the aggregate `ci` check on main.

## What CI does

- A PR runs only the targets whose `paths` it changes. A push to main runs every target.
- A change under `.github/` or `scripts/`, to a file in the top folder, or to a `shared` path runs every target. List an API schema's folder under `shared`.
- A change to `*.md` or `docs/` alone runs nothing.
- CI fails while a tracked file sits in a folder that no target, `shared` or `ignored` entry covers. Code can't arrive without a target that tests it, so the first PR that adds code also adds its target.
- CI fails while `.github/labeler.yml` is behind the map.

Adding a target changes the map and no workflow. Check the map before you push: `git ls-files | .github/scripts/affected.sh --check`.

See [kstack engineering](https://github.com/ky1ejs/kstack/tree/main/plugins/engineering) for repository settings, review gates and dependency updates.
