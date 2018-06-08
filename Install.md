### Prerequisites

To run RERConverge, you will first need to have [R](https://cran.r-project.org/) installed. Package dependencies include *ape*, *phytools*, *compiler*, and *plotrix*.

To install the required package dependencies, run the following:

```
install.packages(c("ape","phytools","compiler","devtools","plotrix"))
```

Then install the RERconverge package with the following:
```
library(devtools)
install_github("nclark-lab/RERconverge")
```