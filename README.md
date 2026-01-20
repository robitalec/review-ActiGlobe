# review-ActiGlobe

Editor for rOpenSci software review of {ActiGlobe} 

Review: https://github.com/ropensci/software-review/issues/732


## TODO

Editor

* [X] Check that template has been properly filled out.
* [ ] Check against policies for fit and overlap. Initiate discussion via Slack #software-review channel if needed for edge cases that haven’t been caught by previous checks by the EiC. If reject, see this section about how to respond.
* [ ] Check that mandatory parts of template are complete. If not, direct authors toward appropriate instructions.
* [ ] For packages needing continuous integration on multiple platforms (cf criteria in this section of the CI chapter) make sure the package gets tested on multiple platforms (having the package built on several operating systems via GitHub Actions for instance).
* [ ] Wherever possible when asking for changes, direct authors to automatic tools such as usethis and styler, and to online resources (sections of this guide, sections of the R packages book) to make your feedback easier to use. Example of editor’s checks.
* [ ] Ideally, the remarks you make should be tackled before reviewers start reviewing.
* [ ] If initial checks show major gaps, request changes before assigning reviewers. If the author mentions changes might take time, apply the holding label via typing @ropensci-review-bot put on hold. You’ll get a reminder every 90 days (in the issue) to check in with the package author(s).
* [ ] If the package raises a new issue for rOpenSci policy, start a conversation in Slack or open a discussion on the rOpenSci forum to discuss it with other editors (example of policy discussion).


## Checks

* [X] codemeta.json missing
* [X] contributing missing
* [X] no return values
* [X] no examples
* [X] fails CI checks
* [X] coverage 86.7%
* [ ] some goodpractice linters fail
  * [ ] no import package as whole
  * [ ] cyclocomp: boot.seci, GetParam, CosinorM.KDE, Act2Daily, write.cosinor
* [ ] some function names duplicated in other packages
  * [ ] DST from ibelief, stream
* [ ] some examples use dontrun
* [ ] gridExtra, viridis in imports but no identified calls
* [ ] spelling, ggthemes, knitr, hms, rmarkdown, testthat, zeallot, mockery in suggests but no identified calls
* [ ] doclines_per_fn_not_exp: 0


## Resources

https://devguide.ropensci.org/softwarereview_editor.html

