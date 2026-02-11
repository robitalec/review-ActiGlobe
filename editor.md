### Editor checks:

- [X] **Documentation**: The package has sufficient documentation available online (README, pkgdown docs) to allow for an assessment of functionality and scope without installing the package. In particular,
    - [X] Is the case for the package well made?
    - [X] Is the reference index page clear (grouped by topic if necessary)?
    - [X] Are vignettes readable, sufficiently detailed and not just perfunctory?
- [X] **Fit**: The package meets criteria for [fit](https://devguide.ropensci.org/policies.html#package-categories) and [overlap](https://devguide.ropensci.org/policies.html#overlap).
- [X] **Installation instructions:** Are installation instructions clear enough for human users?
- [X] **Tests**: If the package has some interactivity / HTTP / plot production etc. are the tests using [state-of-the-art tooling](https://devguide.ropensci.org/building.html#testing)?
- [X] **Contributing information**: Is the documentation for contribution clear enough e.g. tokens for tests, playgrounds?
- [X] **License:** The package has a CRAN or OSI accepted license.
- [X] **Project management**: Are the issue and PR trackers in a good shape, e.g. are there outstanding bugs, is it clear when feature requests are meant to be tackled?
---

#### Editor comments

Install:

- I don't have any issues installing the package locally or from GitHub. 

Package check:

- I'm seeing two issues from the package check on my local machine. One is about installed package size (also on the GitHub Actions result) and the other a test failure checking for AM/PM handling. I don't see this same test failure on the GitHub Actions package check, so I'm not sure exactly where it's coming from. I've pasted my `sessionInfo()` below if you see anything that might help us track it down.

```
checking installed package size ... INFO
 installed size is 22.2Mb
 sub-directories of 1Mb or more:
   Manuscript   8.9Mb
   doc         10.1Mb
   help         2.6Mb
```

```       
Failure (test-TimeFormat.R:66:5): TimeFormat handles 12-hour format with AM/PM
Expected `res2` to equal `c("11:30:45 PM", "08:15:20 AM")`.
Differences:
`actual`:   "11:30:45 "   "08:15:20 "  
`expected`: "11:30:45 PM" "08:15:20 AM"
```

```
sessionInfo()
R version 4.5.2 (2025-10-31)
Platform: x86_64-pc-linux-gnu
Running under: Arch Linux

Matrix products: default
BLAS:   /usr/lib/libblas.so.3.12.0 
LAPACK: /usr/lib/liblapack.so.3.12.0  LAPACK version 3.12.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_DK.UTF-8       
 [4] LC_COLLATE=en_US.UTF-8     LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                  LC_ADDRESS=C              
[10] LC_TELEPHONE=C             LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

time zone: America/St_Johns
tzcode source: system (glibc)

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] ActiGlobe_0.2.2

loaded via a namespace (and not attached):
 [1] vctrs_0.7.1        cli_3.6.5          rlang_1.1.7        ggrepel_0.9.6      generics_0.1.4    
 [6] S7_0.2.1           zoo_1.8-15         glue_1.8.0         viridis_0.6.5      gridExtra_2.3     
[11] hms_1.1.4          scales_1.4.0       grid_4.5.2         tibble_3.3.1       tzdb_0.5.0        
[16] lifecycle_1.0.5    compiler_4.5.2     dplyr_1.2.0        sandwich_3.1-1     RColorBrewer_1.1-3
[21] Rcpp_1.1.1         timechange_0.4.0   pkgconfig_2.0.3    rstudioapi_0.18.0  lattice_0.22-7    
[26] farver_2.1.2       viridisLite_0.4.3  R6_2.6.1           readr_2.1.6        tidyselect_1.2.1  
[31] pillar_1.11.1      parallel_4.5.2     magrittr_2.0.4     tools_4.5.2        gtable_0.3.6      
[36] lubridate_1.9.5    ggplot2_4.0.2     
```


Documentation:

- The [reference index page](https://cwy20030.github.io/ActiGlobe/reference/index.html) is clear with sufficiently detailed descriptions. You could consider using an organization on this page to make it easier for users to navigate and quickly see the breadth of functions {ActiGlobe} offers. See [here](https://r-pkgs.org/website.html#index-organization) for more details.


{goodpractice} checks:

- test failure (mentioned above)
- In the [NAMESPACE](https://github.com/cwy20030/ActiGlobe/blob/3bad045e8a627a2fed9709ba6be3e19ad955bdf9/NAMESPACE#L24-L29), we see multiple packages are imported as a whole. Can you either refactor to only import the specific functions you need from these packages or explain why these packages should be imported as a whole? Please refer to the vignette [using ggplot2 in packages](https://ggplot2.tidyverse.org/articles/ggplot2-in-packages.html) for alternatives specific to ggplot2.

```
── GP ActiGlobe ───────────────────────────────────────────────────────────────────────────────────────

It is good practice to

  ✖ not import packages as a whole, as this can cause name clashes between the
    imported packages. Instead, import only the specific functions you need.
  ✖ checking tests ... Running ‘testthat.R’ ERROR Running the tests in
    ‘tests/testthat.R’ failed. Last 13 lines of output: Updating the summary file [ FAIL 1
    | WARN 0 | SKIP 0 | PASS 201 ] ══ Failed tests
    ════════════════════════════════════════════════════════════════ ── Failure
    ('test-TimeFormat.R:66:5'): TimeFormat handles 12-hour format with AM/PM ── Expected
    `res2` to equal `c("11:30:45 PM", "08:15:20 AM")`. Differences: `actual`: "11:30:45 "
    "08:15:20 " `expected`: "11:30:45 PM" "08:15:20 AM" [ FAIL 1 | WARN 0 | SKIP 0 | PASS
    201 ] Error: ! Test failures. Execution halted
─────────────────────────────────────────────────────────────────────────────────────────────────────── 
```

spelling: 

- I see some spelling mistakes due to words splitting when reflowed to the margin, some French/English mixups, others just misc typos. It might help to add some of the code related words (eg. "pkgcheck", "DateTime", "bibtex") and domain specific words (eg. "Bathyphase", "Actigraphy") to a custom wordlist to reduce false errors. I manually removed ones I thought weren't relevant from the list below. See [here](https://docs.ropensci.org/spelling/reference/wordlist.html) for how to set up the wordlist. 
 
```
devtools::spell_check(pkg_dir)
  WORD                 FOUND IN
actigrpahy           Time-Shift.Rmd:21
activies             FlyEast_adj.Rd:10,12
appened              write.cosinor.Rd:70
arge                 CosinorM.KDE.Rd:31
athelets             FlyEast_adj.Rd:27
                     FlyEast.Rd:24
correspondance       CosinorM.KDE.Rd:23
                     CosinorM.KDE.Rd:5,45,70,103
                     CosinorM.Rd:45,57
                     ggCosinorM.Rd:27,34,50,54
                     write.cosinor.Rd:42,44,79
                     description:1
                     NEWS.md:16,82
                     README.md:169,172
                     Circadian-Analysis.Rmd:19,84,105,146,226,244,265
                     Introduction.Rmd:200
                     Time-Shift.Rmd:122
ecnometrics          README.md:172
Eocnometry           Circadian-Analysis.Rmd:127
FlyEas               NEWS.md:64
jetleg               FlyEast_adj.Rd:26
                     FlyEast.Rd:23
moothing             CosinorM.KDE.Rd:27
paralelle            NEWS.md:26
POSXct               NEWS.md:30
requisits            Graphic-Report.Rmd:64
Residaul             CosinorM.KDE.Rd:153
rhythmetry           Circadian-Analysis.Rmd:226
rhythmometry         CosinorM.KDE.Rd:241
                     CosinorM.Rd:176
Sqaure               Circadian-Analysis.Rmd:57,107
trapizoid            CosinorM.KDE.Rd:60,90
```

```
spelling::spell_check_files('contributing.md')
  WORD            FOUND IN
️             contributing.md:8,83
actigrpahy      contributing.md:260
Afterall        contributing.md:239
emensely        contributing.md:21
Gemeral         contributing.md:13,186
licencing       contributing.md:177
Liscening       contributing.md:13,186
pacakges        contributing.md:252
```

