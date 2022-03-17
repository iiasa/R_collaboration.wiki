Welcome to the R_collaboration wiki!

## Learning R

The [R project website](https://www.r-project.org/) has an [Introduction to R](https://cran.r-project.org/doc/manuals/r-release/R-intro.html) manual.

RStudio has a [learning resources page](https://education.rstudio.com/learn/) for beginners, intermediate users, and experts that is more centered on RStudio products and packages.

## Recommended packages

Albert:
- The [tidyverse](https://www.tidyverse.org/). When your code will be shared with others, try to limit &mdash; as much as possible &mdash; the use of packages beyond the default packages and **tidyverse**. This reduces the number of dependencies and amount of learning others will have to do deal with.

Michiel: 
- [sf](https://cran.r-project.org/web/packages/sf/index.html): encode spatial vector data
- [raster](https://cran.r-project.org/web/packages/raster/raster.pdf) and the more modern [stars](https://cran.r-project.org/web/packages/stars/index.html) for geospatial raster data
- [countrycode](https://cran.r-project.org/web/packages/countrycode/countrycode.pdf): convert country names and country codes
- [wdi](https://cran.r-project.org/web/packages/wbstats): World Development Indicators

Tamas:
- [eurostat](https://cran.r-project.org/web/packages/eurostat): tools to download data from the [Eurostat database](http://ec.europa.eu/eurostat) together with search and manipulation utilities.
- [OECD](https://cran.r-project.org/web/packages/OECD): search and Extract Data from the OECD.
- [Quandl](https://cran.r-project.org/web/packages/Quandl): API Wrapper for [Quandl.com](https://www.quandl.com).
- [wbstats](https://cran.r-project.org/web/packages/wbstats) is handy for obtaining Wold Bank data
- [zoo](https://cran.r-project.org/web/packages/zoo) for time series, data handling, and easy interpolation.

Eleanor:
- [packrat](https://rstudio.github.io/packrat/) or its successor [renv](https://rstudio.github.io/renv/articles/renv.html) for dependency management.

## Recommended reading

Albert:

- [Happy Git and GitHub for the useR](https://happygitwithr.com/).
- [R for Data Science](https://r4ds.had.co.nz/).
- [GitHub actions with R](https://orchid00.github.io/actions_sandbox/).
  * See also [this repository with GitHub actions for R](https://github.com/r-lib/actions#github-actions-for-the-r-language).