Notation on the slides uses the [`latex-math`](https://github.com/slds-lmu/latex-math) repository. 

Please do read the accompanying README and **copy** [`latex-math`](https://github.com/slds-lmu/latex-math) into this repo (otherwise you will not be able to render the slides). 

**Do not clone and do not add it as a submodule.**

`latex-math` is copied verbatim because Overleaf integration based on the GitHub repository does not support submodules unfortunately.

A GitHub actions workflow (see `.github/workflows/update-latex-math.yaml`) is available to automatically update latex-math in this repository via an automatic pull request.

Use the commands defined there, don't define your own. 
- If you have to introduce new notation/symbols you should add it to `latex-math`, after double-checking that  
   - it is consistent with what we already have 
   - you do not overwrite symbols we have already defined differently


## Updating

If you want to add/adapt macros in `latex-math` for use within a given lecture, the simplest way is likely this:

1) Make changes as desire locally in `lecture_*/latex-math`
2) Check  / preview slides, e.g. with the [lecheck](lecheck-cli.md) tool (`lecheck compile -l i2ml --preclean` for example)
3) Port relevant changes to `slds-lmu/latex-math` (via PR or directly)
4) Trigger the [GitHub Actions workflow](GitHub-Actions.md) to update `latex-math` in the lecture repo, which will overwrite any modifications of that directory.
5) Optionally verify the slide checks under this PR and merge
