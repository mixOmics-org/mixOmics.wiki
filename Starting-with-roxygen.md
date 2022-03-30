# Roxygen

`roxygen` is the package we use to automate the formatting of our documentation package-wide. As described in Step 7 of the [General Workflow](https://github.com/mixOmicsTeam/mixOmics/wiki/General-Workflow), you adjust the comments above each function. `roxygen` then takes these comments and formats them nicely into `.Rd` (or R documentation) files. 

## Initiating roxygen

When you set up your `.Rproj` file, you will have access to Build > Configure Build Tools in RStudio. Open this up and make sure the following check box is filled:

![image](https://user-images.githubusercontent.com/60872845/160743255-da9afbb2-0840-4a64-b6e3-98ce70ac3f89.png)

Then click "Configure" and ensure the pop up window looks something like:

![image](https://user-images.githubusercontent.com/60872845/160743337-21aeadea-2bb6-40d7-8dcc-0fe2e284bc57.png)



## Understanding the roxygen format
Read [here](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html) for detailed info on how roxygen works. However, to explain the basics, lets use an example. Open the `auroc.R` file in `/mixOmics/R` and type `?auroc` into the RStudio console. Lets work our way down the `auroc.R` file and see how its turned into the documentation:


### Title

The first line will be the title of the documentation and is a very basic outline of what the function is used for.

```
#' Area Under the Curve (AUC) and Receiver Operating Characteristic (ROC)
#' curves for supervised classification
```

![image](https://user-images.githubusercontent.com/60872845/160744088-a6c575c3-6d2a-4cae-9283-69d62f3748c9.png)

### Description

The next paragraph will be used to fill out the "Description" section of documentation.

```
#' Calculates the AUC and plots ROC for supervised models from s/plsda,
#' mint.s/plsda and block.plsda, block.splsda or wrapper.sgccda functions.
```

![image](https://user-images.githubusercontent.com/60872845/160744128-0fd0a55c-ab7c-407e-bbe8-ffe49a9c16a3.png)

### Details

The text from this point until `roxygen` identifies the `@aliases` tag will be used to fill the "Details" section. This section outlines some of the behind the scenes methodology of the function. It also clarifies the usage of some parameters

```
#' For more than two classes in the categorical outcome Y, the AUC is
#' calculated as one class vs. the other and the ROC curves one class vs. the
#' others are output.
 ............
```

![image](https://user-images.githubusercontent.com/60872845/160744064-ce0109b4-2993-4ac8-92af-95d6af273043.png)

### Usage

The `@aliases` tag is used to define the "Usage" section. This section shows what input objects the function can take and how parameter defaults vary when different input objects are used. For instance, note the presence of the `roc.study` parameter in the `mint.plsda` usage compared to the normal `plsda` usage.

```
#' @aliases auroc auroc.mixo_plsda auroc.mixo_splsda auroc.mint.plsda
#' auroc.mint.splsda auroc.sgccda
```

![image](https://user-images.githubusercontent.com/60872845/160744282-42e0477e-addb-466f-9fc5-491214a1deca.png)

### Arguments

When `roxygen` finds the `@param` tag, it knows to use these to define the input arguments to the function.

```
#' @param object Object of class inherited from one of the following supervised
#' analysis function: "plsda", "splsda", "mint.plsda", "mint.splsda",
#' "block.splsda" or "wrapper.sgccda"
#' @param newdata numeric matrix of predictors, by default set to the training
#' data set (see details).
...........
```

![image](https://user-images.githubusercontent.com/60872845/160745686-cac51c50-d8e9-4447-b7bb-f415968b90f9.png)

### Return

```

```