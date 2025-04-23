Notation on the slides uses the [`latex-math`](https://github.com/slds-lmu/latex-math) repository. 

Please do read the accompanying README and **copy** [`latex-math`](https://github.com/slds-lmu/latex-math) into this repo (otherwise you will not be able to render the slides). 

**Do not clone and do not add it as a submodule.**

`latex-math` is copied verbatim because Overleaf integration based on the GitHub repository does not support submodules unfortunately.

A [GitHub Action](https://github.com/slds-lmu/lecture_service/wiki/GitHub-Actions) (see `.github/workflows/update-latex-math.yaml`) is available to automatically update latex-math in this repository via an automatic pull request.

Use the commands defined there, don't define your own. 
- If you have to introduce new notation/symbols you should add it to `latex-math`, after double-checking that  
   - it is consistent with what we already have 
   - you do not overwrite symbols we have already defined differently

## Updating

Please understand: The `latex-math` folder in your lecture repo is treated as a "read-only" storepoint, where you don't really
edit, work and commit. It is populated from the `slds-lmu/latex-math` parent repo. For convenient updates, there is a GH action. 
Except for "quick testing", updates to the notation are being done in the parent repo, and we "pull in" the new version by the action.

If you want to add/adapt macros in `latex-math` for use within a given lecture, the simplest way is likely this:

1) Make changes as desired locally in `lecture_*/latex-math`.
This means either: 
   - Edit the `./latex-math` folder your **local** clone. 
   - OR: Work on **Overleaf**. Highly recommended to enter "Suggest / Track Changes" mode now, so you track what you did and later can easily revert.
   - Do not commit / push these changes from your local system or on OL, they **will be overwritten** anyway.
2) Check / preview slides, e.g. with the [lecheck](lecheck-cli) tool (`lecheck compile -l i2ml --preclean` for example) or 
by looking at the rendered result in OL.
3) Port relevant changes to `slds-lmu/latex-math` (via PR or directly)
4) Revert the local changes, either via `git reset --hard` or `git checkout main -- latex-math` on your local clone or by rejecting the tracked edits in OL. 
5) Trigger the [GitHub Actions workflow](GitHub-Actions) to update `latex-math` in the lecture repo, 
which will create a PR in your lecture repo (which upates the latex-math folder). The action will trigger
   - a) (**preferred**) if you press the "run workflow" button on GitHub
   - b) if you wait until 6:30 UTC when the cron timer hits
   - c) if you push to the main/master branch (please avoid committing just to trigger a workflow alone!)
1) _Optionally_ verify the slide checks under the PR created by the action.
2) Merge the PR. NOW!
