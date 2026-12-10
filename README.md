
# fbwR

<!-- badges: start -->
<!-- badges: end -->

This is an R package containing the Fish Benefits Workbook (FBW) - a forebay-to-tailrace model of fish passing downstream of large dams. 
The model was originally created as an Excel Workbook by the United States' Army Corps of Engineers in 2014, and was subsequently recreated as an R package by Mairin Deith at the University of British Columbia in 2022.

The package includes functions which, given information about dam hydrology, pool elevation, outflow, and fish behavioural responses to hydrological conditions at the dam, 
calculates dam passage efficiency and survival.

## Installation

### Install from a public repository

The repository is public, so the development version of FBW can be installed from GitHub with:

``` r
# install.packages("devtools")
devtools::install_github("ubc-willamette-lcm-team/fbwR", build_vignettes = TRUE)
```

## Vignette

This package comes with two vignettes. One is a quick-start guide explaining how to use the fbwR package, the other explains data requirements for running the model.

You can access the vignettes using the following R command after the library has been installed: 
``` r
# To see the quickstart vignette:
vignette(package="fbwR", topic = "fbwR-quick-start")
# To see the data requirements vignette:
vignette(package="fbwR", topic = "fbwR-data-needs")
```

## fbwR Shiny app

Once the library is installed, you can also launch a Shiny app front-end to the model. 
The app facilitates uploading and visualize both hydrological and biological variables required by the FBW model, and  input and visualize biological parameter values, and runs the dam passage simulation to generate estimates of fish passage efficiency and survival rates.
Once the fbwR package is installed, you can launch a locally hosted version of the Shiny app like so: 
``` r
fbwR::runApp()
```
