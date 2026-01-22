# review-ActiGlobe

Editor for rOpenSci software review of {ActiGlobe} 

Review: https://github.com/ropensci/software-review/issues/732


## TODO

Editor

* [X] Check that template has been properly filled out.
* [ ] Check against policies for fit and overlap. Initiate discussion via Slack #software-review channel if needed for edge cases that haven’t been caught by previous checks by the EiC. If reject, see this section about how to respond.
  - {acc}, last updated on [CRAN](https://cran.r-project.org/web/packages/acc/) 2016-12, last updated on [GitHub](https://github.com/github-js/acc) 2023-07 (README, License) / 2018-04 (source)
  - {accelerometry}, last updated on [CRAN](https://cran.r-project.org/web/packages/accelerometry/) 2018-08, last updated on [GitHub](https://github.com/vandomed/accelerometry) 2018-12
  - {ActFrag}, last updated on [CRAN](https://cran.r-project.org/web/packages/ActFrag/) 2026-01, last updated on [GitHub](https://github.com/junruidi/ActFrag) 2026-01
	- {Actigraphy}, archive on [CRAN](https://cran.r-project.org/web/packages/Actigraphy/) 2020-12, last updated on [GitHub](https://github.com/junruidi/actigraphy) 2019-09
 - {actigraph.sleepr} not on CRAN, last updated on [GitHub](https://github.com/dipetkov/actigraph.sleepr) 2022-03
 - {actverse}, [not yet on CRAN](https://github.com/danielvartan/actverse/issues/22), last updated on [GitHub](https://github.com/danielvartan/actverse) 2025-11
 - {agcounts}, last updated on [CRAN](https://cran.r-project.org/web/packages/agcounts/) 2024-02, last updated on [GitHub](https://github.com/bhelsel/agcounts) 2024-06
 - {CircaCP}, last updated on [CRAN](https://cran.r-project.org/web/packages/CircaCP/) 2025-11, not on GitHub
 - {GGIR}, last updated on [CRAN](https://cran.r-project.org/web/packages/GGIR/) 2025-09, last updated on [GitHub](https://github.com/wadpac/GGIR) 2025-12
 - {nparACT}, last updated on [CRAN](https://cran.r-project.org/web/packages/nparACT/) 2025-12, last updated on [GitHub](https://github.com/ChristineBlume/nparACT) 2025-12
* [X] Check that mandatory parts of template are complete. If not, direct authors toward appropriate instructions.
* [X] For packages needing continuous integration on multiple platforms (cf criteria in this section of the CI chapter) make sure the package gets tested on multiple platforms (having the package built on several operating systems via GitHub Actions for instance).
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

