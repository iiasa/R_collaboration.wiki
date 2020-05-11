When you have a set of related R functions and possibly test data, consider putting these into a package. This has several benefits:
- An isolated namespace.
- Dependency management.
- A workflow for overview documentation (vignettes) and function and code documentation (using **roxygen2**).
- Workflows for checking and testing.
- Sharing via GitHub, or if you are ambitious, release on [CRAN](https://cran.r-project.org/).
- Easily set up a website for your package and vignettes.

For an example see Michiel's **[globiomvis](https://github.com/iiasa/globiomvis)** package and [its website](https://iiasa.github.io/globiomvis/). Note that for that package we set up automated deployment of the documentation using Travis as per [this guide](https://www.datacamp.com/community/tutorials/cd-package-docs-pkgdown-travis) which provides the benefit of not having to rebuild the site manually when you change documentation.

To learn all about packaging, see the [R Packages book](https://r-pkgs.org/). The book is available in paper form, but the link given is to the online work-in-progress 2nd edition, and as such should contain the most up-to-date information.