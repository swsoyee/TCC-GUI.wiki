In general, if you open the project with RStudio, you only need the following 2 lines of code to complete the installation.

```r
# Install all required packages at once by {renv}
renv::restore()

# When prompted with the `Do you want to proceed? [y/N]:`, input y

# Launch application
shiny::runApp(appDir = "TCC-GUI/")
```

The following is the record of one installation. There may be slight differences depending on the environment, and the records (logs) are for reference only.

```r
R version 4.2.1 (2022-06-23) -- "Funny-Looking Kid"
Copyright (C) 2022 The R Foundation for Statistical Computing
Platform: x86_64-apple-darwin17.0 (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

  Natural language support but running in an English locale

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

# Bootstrapping renv 0.17.0 --------------------------------------------------
* Downloading renv 0.17.0 ... OK (downloaded binary)
* Installing renv 0.17.0 ... Done!
* Successfully installed and loaded renv 0.17.0.
Installing BiocManager [1.30.20] ...
	OK [linked cache in 0.36 milliseconds]
* Installed 1 package in 9 milliseconds.
* Project '~/Downloads/TCC-GUI-master' loaded. [renv 0.17.0]
* One or more packages recorded in the lockfile are not installed.
* Use `renv::status()` for more details.
> renv::restore()
The following package(s) will be updated:

# Bioconductor =======================
- AnnotationDbi          [* -> 1.60.2]
- Biobase                [* -> 2.58.0]
- BiocGenerics           [* -> 0.44.0]
- BiocParallel           [* -> 1.32.5]
- BiocVersion            [* -> 3.16.0]
- Biostrings             [* -> 2.66.0]
- DESeq2                 [* -> 1.38.3]
- DelayedArray           [* -> 0.24.0]
- GenomeInfoDb           [* -> 1.34.9]
- GenomeInfoDbData       [* -> 1.2.9]
- GenomicRanges          [* -> 1.50.2]
- IRanges                [* -> 2.32.0]
- KEGGREST               [* -> 1.38.0]
- MatrixGenerics         [* -> 1.10.0]
- ROC                    [* -> 1.74.0]
- S4Vectors              [* -> 0.36.2]
- SummarizedExperiment   [* -> 1.28.0]
- TCC                    [* -> 1.38.0]
- XVector                [* -> 0.38.0]
- annotate               [* -> 1.76.0]
- baySeq                 [* -> 2.32.0]
- edgeR                  [* -> 3.40.2]
- geneplotter            [* -> 1.76.0]
- limma                  [* -> 3.54.2]
- zlibbioc               [* -> 1.44.0]

# CRAN ===============================
- MASS                   [7.3-57 -> 7.3-58.3]
- Matrix                 [1.4-1 -> 1.5-3]
- cluster                [2.1.3 -> 2.1.4]
- codetools              [0.2-18 -> 0.2-19]
- mgcv                   [1.8-40 -> 1.8-42]
- nlme                   [3.1-157 -> 3.1-162]
- BH                     [* -> 1.81.0-1]
- DBI                    [* -> 1.1.3]
- DT                     [* -> 0.24]
- R6                     [* -> 2.5.1]
- RColorBrewer           [* -> 1.1-3]
- RCurl                  [* -> 1.98-1.10]
- RSQLite                [* -> 2.3.0]
- Rcpp                   [* -> 1.0.10]
- RcppArmadillo          [* -> 0.12.0.1.0]
- TSP                    [* -> 1.2-3]
- XML                    [* -> 3.99-0.13]
- abind                  [* -> 1.4-5]
- anytime                [* -> 0.3.9]
- askpass                [* -> 1.1]
- assertthat             [* -> 0.2.1]
- base64enc              [* -> 0.1-3]
- bit                    [* -> 4.0.5]
- bit64                  [* -> 4.0.5]
- bitops                 [* -> 1.0-7]
- blob                   [* -> 1.2.3]
- bslib                  [* -> 0.4.2]
- ca                     [* -> 0.71.1]
- cachem                 [* -> 1.0.7]
- callr                  [* -> 3.7.3]
- cli                    [* -> 3.6.0]
- colorspace             [* -> 2.1-0]
- commonmark             [* -> 1.8.0]
- cpp11                  [* -> 0.4.3]
- crayon                 [* -> 1.5.2]
- crosstalk              [* -> 1.2.0]
- curl                   [* -> 5.0.0]
- data.table             [* -> 1.14.8]
- dendextend             [* -> 1.16.0]
- digest                 [* -> 0.6.31]
- dplyr                  [* -> 1.1.0]
- egg                    [* -> 0.4.5]
- ellipsis               [* -> 0.3.2]
- evaluate               [* -> 0.20]
- fansi                  [* -> 1.0.4]
- farver                 [* -> 2.1.1]
- fastmap                [* -> 1.1.1]
- fontawesome            [* -> 0.3.0]
- foreach                [* -> 1.5.2]
- formatR                [* -> 1.14]
- fs                     [* -> 1.6.1]
- futile.logger          [* -> 1.4.3]
- futile.options         [* -> 1.0.1]
- gclus                  [* -> 1.3.2]
- generics               [* -> 0.1.3]
- ggplot2                [* -> 3.4.1]
- glue                   [* -> 1.6.2]
- gridExtra              [* -> 2.3]
- gtable                 [* -> 0.3.1]
- heatmaply              [* -> 1.4.2]
- highr                  [* -> 0.10]
- htmltools              [* -> 0.5.4]
- htmlwidgets            [* -> 1.6.1]
- httpuv                 [* -> 1.6.6]
- httr                   [* -> 1.4.5]
- isoband                [* -> 0.2.7]
- iterators              [* -> 1.0.14]
- jquerylib              [* -> 0.1.4]
- jsonlite               [* -> 1.8.4]
- knitr                  [* -> 1.42]
- labeling               [* -> 0.4.2]
- lambda.r               [* -> 1.2.4]
- later                  [* -> 1.3.0]
- lazyeval               [* -> 0.2.2]
- lifecycle              [* -> 1.0.3]
- locfit                 [* -> 1.5-9.7]
- magrittr               [* -> 2.0.3]
- markdown               [* -> 1.1]
- matrixStats            [* -> 0.63.0]
- memoise                [* -> 2.0.1]
- mime                   [* -> 0.12]
- munsell                [* -> 0.5.0]
- openssl                [* -> 2.0.6]
- packrat                [* -> 0.9.1]
- pillar                 [* -> 1.8.1]
- pkgconfig              [* -> 2.0.3]
- plogr                  [* -> 0.2.0]
- plotly                 [* -> 4.10.1]
- plyr                   [* -> 1.8.8]
- png                    [* -> 0.1-8]
- processx               [* -> 3.8.0]
- promises               [* -> 1.2.0.1]
- ps                     [* -> 1.7.2]
- purrr                  [* -> 1.0.1]
- qap                    [* -> 0.1-2]
- rappdirs               [* -> 0.3.3]
- registry               [* -> 0.5-1]
- reshape2               [* -> 1.4.4]
- rlang                  [* -> 1.0.6]
- rmarkdown              [* -> 2.20]
- rsconnect              [* -> 0.8.29]
- rstudioapi             [* -> 0.14]
- sass                   [* -> 0.4.5]
- scales                 [* -> 1.2.1]
- seriation              [* -> 1.4.2]
- shiny                  [* -> 1.7.2]
- shinyBS                [* -> 0.61.1]
- shinyWidgets           [* -> 0.7.3]
- shinycssloaders        [* -> 1.0.0]
- shinydashboard         [* -> 0.7.2]
- snow                   [* -> 0.4-4]
- sourcetools            [* -> 0.1.7]
- stringi                [* -> 1.7.12]
- stringr                [* -> 1.5.0]
- sys                    [* -> 3.4.1]
- tibble                 [* -> 3.2.0]
- tidyr                  [* -> 1.3.0]
- tidyselect             [* -> 1.2.0]
- tinytex                [* -> 0.44]
- utf8                   [* -> 1.2.3]
- vctrs                  [* -> 0.5.2]
- viridis                [* -> 0.6.2]
- viridisLite            [* -> 0.4.1]
- webshot                [* -> 0.5.4]
- withr                  [* -> 2.5.0]
- xfun                   [* -> 0.37]
- xtable                 [* -> 1.8-4]
- yaml                   [* -> 2.3.7]

Do you want to proceed? [y/N]: y
Retrieving 'https://bioconductor.org/packages/3.16/bioc/bin/macosx/contrib/4.2/BiocVersion_3.16.0.tgz' ...
	OK [downloaded 5.6 Kb in 0.11 seconds]
Installing cluster [2.1.4] ...
	OK [linked cache in 0.3 milliseconds]
Installing codetools [0.2-19] ...
	OK [linked cache in 0.27 milliseconds]
Installing MASS [7.3-58.3] ...
	OK [linked cache in 0.34 milliseconds]
Installing Matrix [1.5-3] ...
	OK [linked cache in 0.35 milliseconds]
Installing nlme [3.1-162] ...
	OK [linked cache in 0.35 milliseconds]
Installing mgcv [1.8-42] ...
	OK [linked cache in 0.43 milliseconds]
Installing DBI [1.1.3] ...
	OK [linked cache in 0.32 milliseconds]
Installing bit [4.0.5] ...
	OK [linked cache in 0.36 milliseconds]
Installing bit64 [4.0.5] ...
	OK [linked cache in 0.3 milliseconds]
Installing rlang [1.0.6] ...
	OK [linked cache in 0.36 milliseconds]
Installing cli [3.6.0] ...
	OK [linked cache in 0.39 milliseconds]
Installing glue [1.6.2] ...
	OK [linked cache in 0.32 milliseconds]
Installing lifecycle [1.0.3] ...
	OK [linked cache in 0.29 milliseconds]
Installing vctrs [0.5.2] ...
	OK [linked cache in 0.31 milliseconds]
Installing blob [1.2.3] ...
	OK [linked cache in 0.39 milliseconds]
Installing fastmap [1.1.1] ...
	OK [linked cache in 0.37 milliseconds]
Installing cachem [1.0.7] ...
	OK [linked cache in 0.33 milliseconds]
Installing memoise [2.0.1] ...
	OK [linked cache in 0.31 milliseconds]
Installing pkgconfig [2.0.3] ...
	OK [linked cache in 0.3 milliseconds]
Installing plogr [0.2.0] ...
	OK [linked cache in 0.3 milliseconds]
Installing cpp11 [0.4.3] ...
	OK [linked cache in 0.45 milliseconds]
Installing RSQLite [2.3.0] ...
	OK [linked cache in 0.38 milliseconds]
Installing BiocGenerics [0.44.0] ...
	OK [linked cache in 0.36 milliseconds]
Installing S4Vectors [0.36.2] ...
	OK [linked cache in 0.37 milliseconds]
Installing curl [5.0.0] ...
	OK [linked cache in 0.33 milliseconds]
Installing jsonlite [1.8.4] ...
	OK [linked cache in 0.33 milliseconds]
Installing mime [0.12] ...
	OK [linked cache in 0.35 milliseconds]
Installing sys [3.4.1] ...
	OK [linked cache in 0.37 milliseconds]
Installing askpass [1.1] ...
	OK [linked cache in 0.34 milliseconds]
Installing openssl [2.0.6] ...
	OK [linked cache in 0.31 milliseconds]
Installing R6 [2.5.1] ...
	OK [linked cache in 0.45 milliseconds]
Installing httr [1.4.5] ...
	OK [linked cache in 0.35 milliseconds]
Installing png [0.1-8] ...
	OK [linked cache in 0.27 milliseconds]
Installing crayon [1.5.2] ...
	OK [linked cache in 0.28 milliseconds]
Installing IRanges [2.32.0] ...
	OK [linked cache in 0.31 milliseconds]
Installing zlibbioc [1.44.0] ...
	OK [linked cache in 0.51 milliseconds]
Installing XVector [0.38.0] ...
	OK [linked cache in 0.33 milliseconds]
Installing bitops [1.0-7] ...
	OK [linked cache in 0.3 milliseconds]
Installing RCurl [1.98-1.10] ...
	OK [linked cache in 0.27 milliseconds]
Installing GenomeInfoDbData [1.2.9] ...
	OK [linked cache in 0.34 milliseconds]
Installing GenomeInfoDb [1.34.9] ...
	OK [linked cache in 0.37 milliseconds]
Installing Biostrings [2.66.0] ...
	OK [linked cache in 0.33 milliseconds]
Installing KEGGREST [1.38.0] ...
	OK [linked cache in 0.3 milliseconds]
Installing Biobase [2.58.0] ...
	OK [linked cache in 0.41 milliseconds]
Installing AnnotationDbi [1.60.2] ...
	OK [linked cache in 0.42 milliseconds]
Installing BH [1.81.0-1] ...
	OK [linked cache in 0.32 milliseconds]
Installing formatR [1.14] ...
	OK [linked cache in 0.34 milliseconds]
Installing lambda.r [1.2.4] ...
	OK [linked cache in 0.35 milliseconds]
Installing futile.options [1.0.1] ...
	OK [linked cache in 0.37 milliseconds]
Installing futile.logger [1.4.3] ...
	OK [linked cache in 0.44 milliseconds]
Installing snow [0.4-4] ...
	OK [linked cache in 0.35 milliseconds]
Installing BiocParallel [1.32.5] ...
	OK [linked cache in 0.36 milliseconds]
Installing BiocVersion [3.16.0] ...
	OK [installed binary in 0.84 seconds]
Moving BiocVersion [3.16.0] into the cache ...
	OK [moved to cache in 1.4 millisecond]
Installing matrixStats [0.63.0] ...
	OK [linked cache in 0.35 milliseconds]
Installing locfit [1.5-9.7] ...
	OK [linked cache in 0.32 milliseconds]
Installing RColorBrewer [1.1-3] ...
	OK [linked cache in 0.36 milliseconds]
Installing xtable [1.8-4] ...
	OK [linked cache in 0.37 milliseconds]
Installing XML [3.99-0.13] ...
	OK [linked cache in 0.37 milliseconds]
Installing annotate [1.76.0] ...
	OK [linked cache in 0.39 milliseconds]
Installing geneplotter [1.76.0] ...
	OK [linked cache in 0.39 milliseconds]
Installing gtable [0.3.1] ...
	OK [linked cache in 0.37 milliseconds]
Installing isoband [0.2.7] ...
	OK [linked cache in 0.37 milliseconds]
Installing farver [2.1.1] ...
	OK [linked cache in 0.37 milliseconds]
Installing labeling [0.4.2] ...
	OK [linked cache in 0.31 milliseconds]
Installing colorspace [2.1-0] ...
	OK [linked cache in 0.42 milliseconds]
Installing munsell [0.5.0] ...
	OK [linked cache in 0.3 milliseconds]
Installing viridisLite [0.4.1] ...
	OK [linked cache in 0.4 milliseconds]
Installing scales [1.2.1] ...
	OK [linked cache in 0.48 milliseconds]
Installing fansi [1.0.4] ...
	OK [linked cache in 0.4 milliseconds]
Installing magrittr [2.0.3] ...
	OK [linked cache in 0.34 milliseconds]
Installing utf8 [1.2.3] ...
	OK [linked cache in 0.45 milliseconds]
Installing pillar [1.8.1] ...
	OK [linked cache in 0.34 milliseconds]
Installing tibble [3.2.0] ...
	OK [linked cache in 0.47 milliseconds]
Installing withr [2.5.0] ...
	OK [linked cache in 0.36 milliseconds]
Installing ggplot2 [3.4.1] ...
	OK [linked cache in 0.39 milliseconds]
Installing Rcpp [1.0.10] ...
	OK [linked cache in 0.42 milliseconds]
Installing GenomicRanges [1.50.2] ...
	OK [linked cache in 0.41 milliseconds]
Installing MatrixGenerics [1.10.0] ...
	OK [linked cache in 0.34 milliseconds]
Installing DelayedArray [0.24.0] ...
	OK [linked cache in 0.51 milliseconds]
Installing SummarizedExperiment [1.28.0] ...
	OK [linked cache in 0.4 milliseconds]
Installing RcppArmadillo [0.12.0.1.0] ...
	OK [linked cache in 0.4 milliseconds]
Installing DESeq2 [1.38.3] ...
	OK [linked cache in 0.33 milliseconds]
Installing digest [0.6.31] ...
	OK [linked cache in 0.36 milliseconds]
Installing base64enc [0.1-3] ...
	OK [linked cache in 0.44 milliseconds]
Installing ellipsis [0.3.2] ...
	OK [linked cache in 0.35 milliseconds]
Installing htmltools [0.5.4] ...
	OK [linked cache in 0.32 milliseconds]
Installing yaml [2.3.7] ...
	OK [linked cache in 0.31 milliseconds]
Installing evaluate [0.20] ...
	OK [linked cache in 0.31 milliseconds]
Installing xfun [0.37] ...
	OK [linked cache in 0.3 milliseconds]
Installing highr [0.10] ...
	OK [linked cache in 0.44 milliseconds]
Installing knitr [1.42] ...
	OK [linked cache in 0.33 milliseconds]
Installing fs [1.6.1] ...
	OK [linked cache in 0.32 milliseconds]
Installing rappdirs [0.3.3] ...
	OK [linked cache in 0.38 milliseconds]
Installing sass [0.4.5] ...
	OK [linked cache in 0.49 milliseconds]
Installing jquerylib [0.1.4] ...
	OK [linked cache in 0.35 milliseconds]
Installing bslib [0.4.2] ...
	OK [linked cache in 0.41 milliseconds]
Installing stringi [1.7.12] ...
	OK [linked cache in 0.36 milliseconds]
Installing stringr [1.5.0] ...
	OK [linked cache in 0.43 milliseconds]
Installing tinytex [0.44] ...
	OK [linked cache in 0.36 milliseconds]
Installing rmarkdown [2.20] ...
	OK [linked cache in 0.41 milliseconds]
Installing htmlwidgets [1.6.1] ...
	OK [linked cache in 0.47 milliseconds]
Installing lazyeval [0.2.2] ...
	OK [linked cache in 0.38 milliseconds]
Installing crosstalk [1.2.0] ...
	OK [linked cache in 0.39 milliseconds]
Installing later [1.3.0] ...
	OK [linked cache in 0.33 milliseconds]
Installing promises [1.2.0.1] ...
	OK [linked cache in 0.4 milliseconds]
Installing DT [0.24] ...
	OK [linked cache in 0.33 milliseconds]
Installing ROC [1.74.0] ...
	OK [linked cache in 0.34 milliseconds]
Installing limma [3.54.2] ...
	OK [linked cache in 0.29 milliseconds]
Installing edgeR [3.40.2] ...
	OK [linked cache in 0.29 milliseconds]
Installing abind [1.4-5] ...
	OK [linked cache in 0.37 milliseconds]
Installing baySeq [2.32.0] ...
	OK [linked cache in 0.36 milliseconds]
Installing TCC [1.38.0] ...
	OK [linked cache in 0.34 milliseconds]
Installing iterators [1.0.14] ...
	OK [linked cache in 0.34 milliseconds]
Installing foreach [1.5.2] ...
	OK [linked cache in 0.34 milliseconds]
Installing TSP [1.2-3] ...
	OK [linked cache in 0.38 milliseconds]
Installing anytime [0.3.9] ...
	OK [linked cache in 0.34 milliseconds]
Installing assertthat [0.2.1] ...
	OK [linked cache in 0.36 milliseconds]
Installing ca [0.71.1] ...
	OK [linked cache in 0.29 milliseconds]
Installing ps [1.7.2] ...
	OK [linked cache in 0.27 milliseconds]
Installing processx [3.8.0] ...
	OK [linked cache in 0.43 milliseconds]
Installing callr [3.7.3] ...
	OK [linked cache in 0.34 milliseconds]
Installing commonmark [1.8.0] ...
	OK [linked cache in 0.28 milliseconds]
Installing data.table [1.14.8] ...
	OK [linked cache in 0.36 milliseconds]
Installing gridExtra [2.3] ...
	OK [linked cache in 0.29 milliseconds]
Installing viridis [0.6.2] ...
	OK [linked cache in 0.4 milliseconds]
Installing dendextend [1.16.0] ...
	OK [linked cache in 0.32 milliseconds]
Installing generics [0.1.3] ...
	OK [linked cache in 0.32 milliseconds]
Installing tidyselect [1.2.0] ...
	OK [linked cache in 0.31 milliseconds]
Installing dplyr [1.1.0] ...
	OK [linked cache in 0.39 milliseconds]
Installing egg [0.4.5] ...
	OK [linked cache in 0.35 milliseconds]
Installing fontawesome [0.3.0] ...
	OK [linked cache in 0.29 milliseconds]
Installing gclus [1.3.2] ...
	OK [linked cache in 0.32 milliseconds]
Installing plyr [1.8.8] ...
	OK [linked cache in 0.29 milliseconds]
Installing reshape2 [1.4.4] ...
	OK [linked cache in 0.42 milliseconds]
Installing qap [0.1-2] ...
	OK [linked cache in 0.34 milliseconds]
Installing registry [0.5-1] ...
	OK [linked cache in 0.33 milliseconds]
Installing seriation [1.4.2] ...
	OK [linked cache in 0.34 milliseconds]
Installing webshot [0.5.4] ...
	OK [linked cache in 0.28 milliseconds]
Installing purrr [1.0.1] ...
	OK [linked cache in 0.33 milliseconds]
Installing tidyr [1.3.0] ...
	OK [linked cache in 0.33 milliseconds]
Installing plotly [4.10.1] ...
	OK [linked cache in 0.31 milliseconds]
Installing heatmaply [1.4.2] ...
	OK [linked cache in 0.37 milliseconds]
Installing httpuv [1.6.6] ...
	OK [linked cache in 0.33 milliseconds]
Installing markdown [1.1] ...
	OK [linked cache in 0.4 milliseconds]
Installing packrat [0.9.1] ...
	OK [linked cache in 0.36 milliseconds]
Installing rstudioapi [0.14] ...
	OK [linked cache in 0.32 milliseconds]
Installing rsconnect [0.8.29] ...
	OK [linked cache in 0.32 milliseconds]
Installing sourcetools [0.1.7] ...
	OK [linked cache in 0.34 milliseconds]
Installing shiny [1.7.2] ...
	OK [linked cache in 0.34 milliseconds]
Installing shinyBS [0.61.1] ...
	OK [linked cache in 0.29 milliseconds]
Installing shinyWidgets [0.7.3] ...
	OK [linked cache in 0.27 milliseconds]
Installing shinycssloaders [1.0.0] ...
	OK [linked cache in 0.3 milliseconds]
Installing shinydashboard [0.7.2] ...
	OK [linked cache in 0.36 milliseconds]
> shiny::runApp(appDir = "TCC-GUI/")
Loading required package: shiny

Attaching package: ‘shinydashboard’

The following object is masked from ‘package:graphics’:

    box

Loading required package: ggplot2

Attaching package: ‘plotly’

The following object is masked from ‘package:ggplot2’:

    last_plot

The following object is masked from ‘package:stats’:

    filter

The following object is masked from ‘package:graphics’:

    layout


Attaching package: ‘dplyr’

The following objects are masked from ‘package:stats’:

    filter, lag

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union

Loading required package: DESeq2
Warning: package ‘DESeq2’ was built under R version 4.2.2
Loading required package: S4Vectors
Warning: package ‘S4Vectors’ was built under R version 4.2.2
Loading required package: stats4
Loading required package: BiocGenerics

Attaching package: ‘BiocGenerics’

The following objects are masked from ‘package:dplyr’:

    combine, intersect, setdiff, union

The following objects are masked from ‘package:stats’:

    IQR, mad, sd, var, xtabs

The following objects are masked from ‘package:base’:

    anyDuplicated, aperm, append, as.data.frame, basename, cbind, colnames, dirname, do.call, duplicated, eval, evalq, Filter, Find,
    get, grep, grepl, intersect, is.unsorted, lapply, Map, mapply, match, mget, order, paste, pmax, pmax.int, pmin, pmin.int, Position,
    rank, rbind, Reduce, rownames, sapply, setdiff, sort, table, tapply, union, unique, unsplit, which.max, which.min


Attaching package: ‘S4Vectors’

The following objects are masked from ‘package:dplyr’:

    first, rename

The following object is masked from ‘package:plotly’:

    rename

The following objects are masked from ‘package:base’:

    expand.grid, I, unname

Loading required package: IRanges

Attaching package: ‘IRanges’

The following objects are masked from ‘package:dplyr’:

    collapse, desc, slice

The following object is masked from ‘package:plotly’:

    slice

Loading required package: GenomicRanges
Warning: package ‘GenomicRanges’ was built under R version 4.2.2
Loading required package: GenomeInfoDb
Warning: package ‘GenomeInfoDb’ was built under R version 4.2.2
Loading required package: SummarizedExperiment
Loading required package: MatrixGenerics
Loading required package: matrixStats

Attaching package: ‘matrixStats’

The following object is masked from ‘package:dplyr’:

    count


Attaching package: ‘MatrixGenerics’

The following objects are masked from ‘package:matrixStats’:

    colAlls, colAnyNAs, colAnys, colAvgsPerRowSet, colCollapse, colCounts, colCummaxs, colCummins, colCumprods, colCumsums, colDiffs,
    colIQRDiffs, colIQRs, colLogSumExps, colMadDiffs, colMads, colMaxs, colMeans2, colMedians, colMins, colOrderStats, colProds,
    colQuantiles, colRanges, colRanks, colSdDiffs, colSds, colSums2, colTabulates, colVarDiffs, colVars, colWeightedMads,
    colWeightedMeans, colWeightedMedians, colWeightedSds, colWeightedVars, rowAlls, rowAnyNAs, rowAnys, rowAvgsPerColSet, rowCollapse,
    rowCounts, rowCummaxs, rowCummins, rowCumprods, rowCumsums, rowDiffs, rowIQRDiffs, rowIQRs, rowLogSumExps, rowMadDiffs, rowMads,
    rowMaxs, rowMeans2, rowMedians, rowMins, rowOrderStats, rowProds, rowQuantiles, rowRanges, rowRanks, rowSdDiffs, rowSds, rowSums2,
    rowTabulates, rowVarDiffs, rowVars, rowWeightedMads, rowWeightedMeans, rowWeightedMedians, rowWeightedSds, rowWeightedVars

Loading required package: Biobase
Welcome to Bioconductor

    Vignettes contain introductory material; view with 'browseVignettes()'. To cite Bioconductor, see 'citation("Biobase")', and for
    packages 'citation("pkgname")'.


Attaching package: ‘Biobase’

The following object is masked from ‘package:MatrixGenerics’:

    rowMedians

The following objects are masked from ‘package:matrixStats’:

    anyMissing, rowMedians

Loading required package: edgeR
Warning: package ‘edgeR’ was built under R version 4.2.2
Loading required package: limma
Warning: package ‘limma’ was built under R version 4.2.2

Attaching package: ‘limma’

The following object is masked from ‘package:DESeq2’:

    plotMA

The following object is masked from ‘package:BiocGenerics’:

    plotMA

Loading required package: baySeq
Loading required package: abind
Loading required package: parallel

Attaching package: ‘baySeq’

The following object is masked from ‘package:dplyr’:

    groups

The following object is masked from ‘package:plotly’:

    groups

Loading required package: ROC

Attaching package: ‘TCC’

The following object is masked from ‘package:edgeR’:

    calcNormFactors


Attaching package: ‘DT’

The following objects are masked from ‘package:shiny’:

    dataTableOutput, renderDataTable

Loading required package: viridis
Loading required package: viridisLite

======================
Welcome to heatmaply version 1.4.2

Type citation('heatmaply') for how to cite the package.
Type ?heatmaply for the main documentation.

The github page is: https://github.com/talgalili/heatmaply/
Please submit your suggestions and bug-reports at: https://github.com/talgalili/heatmaply/issues
You may ask questions at stackoverflow, use the r and heatmaply tags: 
	 https://stackoverflow.com/questions/tagged/heatmaply
======================


Attaching package: ‘heatmaply’

The following object is masked from ‘package:BiocGenerics’:

    normalize

data.table 1.14.8 using 1 threads (see ?getDTthreads).  Latest news: r-datatable.com
**********
This installation of data.table has not detected OpenMP support. It should still work but in single-threaded mode.
This is a Mac. Please read https://mac.r-project.org/openmp/. Please engage with Apple and ask them for support. Check r-datatable.com for updates, and our Mac instructions here: https://github.com/Rdatatable/data.table/wiki/Installation. After several years of many reports of installation problems on Mac, it's time to gingerly point out that there have been no similar problems on Windows or Linux.
**********

Attaching package: ‘data.table’

The following object is masked from ‘package:SummarizedExperiment’:

    shift

The following object is masked from ‘package:GenomicRanges’:

    shift

The following object is masked from ‘package:IRanges’:

    shift

The following objects are masked from ‘package:S4Vectors’:

    first, second

The following objects are masked from ‘package:dplyr’:

    between, first, last


Attaching package: ‘tidyr’

The following object is masked from ‘package:S4Vectors’:

    expand


Attaching package: ‘MASS’

The following object is masked from ‘package:dplyr’:

    select

The following object is masked from ‘package:plotly’:

    select


Listening on http://127.0.0.1:4272
```