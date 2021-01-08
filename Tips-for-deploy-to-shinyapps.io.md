Bioconductor repository must be specified before deployment.

```r
library(BiocManager)
options(repos = BiocManager::repositories())
```

References: [Failing to deploy shinyapp depending on Bioconductor packages](https://community.rstudio.com/t/failing-to-deploy-shinyapp-depending-on-bioconductor-packages/6970)