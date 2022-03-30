`roxygen` is the package we use to automate the formatting of our documentation package-wide. As described in Step 7 of the [General Workflow](https://github.com/mixOmicsTeam/mixOmics/wiki/General-Workflow), you adjust the comments above each function. `roxygen` then takes these comments and formats them nicely into `.Rd` (or R documentation) files. 

# Initiating roxygen

When you set up your `.Rproj` file, you will have access to Build > Configure Build Tools in RStudio. Open this up and make sure the following check box is filled:

![image](https://user-images.githubusercontent.com/60872845/160743255-da9afbb2-0840-4a64-b6e3-98ce70ac3f89.png)

Then click "Configure" and ensure the pop up window looks something like:

![image](https://user-images.githubusercontent.com/60872845/160743337-21aeadea-2bb6-40d7-8dcc-0fe2e284bc57.png)



# Understanding the roxygen format
Read [here](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html) for detailed info on how roxygen works. However, to explain the basics, lets use an example. Open the `auroc.R` file in `/mixOmics/R` and type `?auroc` into the RStudio console. Lets work our way down the `auroc.R` file and see how its turned into the documentation:


## Title

The first line will be the title of the documentation and is a very basic outline of what the function is used for.

```
#' Area Under the Curve (AUC) and Receiver Operating Characteristic (ROC)
#' curves for supervised classification
```

## Description

The next paragraph will be used to fill out the "Description" section of documentation.

```
#' Calculates the AUC and plots ROC for supervised models from s/plsda,
#' mint.s/plsda and block.plsda, block.splsda or wrapper.sgccda functions.
```

## Details

The text from this point until `roxygen` identifies the `@aliases` tag will be used to fill the "Details" section. This section outlines some of the behind the scenes methodology of the function. It also clarifies the usage of some parameters

```
#' For more than two classes in the categorical outcome Y, the AUC is
#' calculated as one class vs. the other and the ROC curves one class vs. the
#' others are output.
 ............
```

## Usage

The `@aliases` tag is used to define the "Usage" section. This section shows what input objects the function can take and how parameter defaults vary when different input objects are used. For instance, note the presence of the `roc.study` parameter in the `mint.plsda` usage compared to the normal `plsda` usage.

```
#' @aliases auroc auroc.mixo_plsda auroc.mixo_splsda auroc.mint.plsda
#' auroc.mint.splsda auroc.sgccda
```

## Arguments

When `roxygen` finds the `@param` tag, it knows to use these to define the input arguments to the function.

```
#' @param object Object of class inherited from one of the following supervised
#' analysis function: "plsda", "splsda", "mint.plsda", "mint.splsda",
#' "block.splsda" or "wrapper.sgccda"
#' @param newdata numeric matrix of predictors, by default set to the training
#' data set (see details).
...........
```

## Return

This section outlines what the output object contains and how it is structured. If the output is is a list, you will see numerous `\{item}` calls defining each component of that list.

```
@return Depending on the type of object used, a list that contains: The AUC
#' and Wilcoxon test pvalue for each 'one vs other' classes comparison
#' performed, either per component (splsda, plsda, mint.plsda, mint.splsda), or
#' per block and per component (wrapper.sgccda, block.plsda, blocksplsda).
```

## Examples

This tag makes reference to a specific `R` file which contains code to be shown as an example of the function's usage. If you want to adjust the examples, navigate to this file and adjust it accordingly.

```
#' @example ./examples/auroc-examples.R
```