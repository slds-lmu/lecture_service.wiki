Notation on the slides uses the [`latex-math`](https://github.com/slds-lmu/latex-math) repository. 

Please do read the accompanying README and **copy** [`latex-math`](https://github.com/slds-lmu/latex-math) into this repo (otherwise you will not be able to render the slides). 

**Do not clone and do not add it as a submodule.**

`latex-math` is copied verbatim because Overleaf integration based on the GitHub repository does not support submodules unfortunately.

A GitHub actions workflow (see `.github/workflows/update-latex-math.yaml`) is available to automatically update latex-math in this repository via an automatic pull request.

Use the commands defined there, don't define your own. 
- If you have to introduce new notation/symbols you should add it to `latex-math`, after double-checking that  
   - it is consistent with what we already have 
   - you do not overwrite symbols we have already defined differently
