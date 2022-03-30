This page will outline the workflow of implementing a fix for a bug or a feature/enhancement noted by you or a `mixOmics` user.

# Step 1: GitHub Issue

Check that the 'bug', 'feature-request' or 'enhancement' label has been applied and make sure you (or another contributor) has been assigned. Ensure that the issue has been added to the `mixOmics-development` Project and placed in an appropriate column.

### If a user has generated the Issue:

The first step is to evaluate the user generated Issue. Check that the description correctly and succinctly outlines the issue. 
If its a bug, **ensure** that there is `reprex` generated code chunk(s) which display what specifically is causing the issue (with the `sessionInfo()` included). For feature requests/enhancements, if they are able to show how it would look, that is desirable but not as necessary. While users may have suggestions as to how to implement it, do not take this on face value. A good example of a user submitted bug and feature request Issue looks something like [Issue #164](https://github.com/mixOmicsTeam/mixOmics/issues/164) and [Issue #141](https://github.com/mixOmicsTeam/mixOmics/issues/141) respectively.

If the user has neglected the template available, copy the template and fill it out yourself within a comment under the initial Issue post. An example of this can be found [here](https://github.com/mixOmicsTeam/mixOmics/issues/192). In the case where you cannot reproduce a bug (and hence cannot include a `reprex` of the situation) tag the user and request that they:

* check their version of `mixOmics` and `R`,
* if they are out of date, to update them,
* include a follow up post using the template - emphasising the inclusion of `reprex` generated code chunks.

Then apply the "awaiting-user" label and wait for a reply. Move onto other things in the mean time

### If you have noticed this OR is was reported on the [Discourse Forum](https://mixomics-users.discourse.group/):

In this is the case, then you will need to generate a GitHub Issue. _**Follow the template!**_ 

For bugs, the most important part of this is producing a `reprex` of the issue. If it is submitted via the discourse forum and you are unable to reproduce it, make the same requests to the user as listed above.

From here to **Step 8**, everything occurs on your local machine.

# Step 2: Create a branch

Within GitHub desktop, create a branch. For instance, if this is GitHub Issue #203, name the branch 'issue-203'. Ensure that this branch is active whenever making adjustments in relation to this Issue, such that all updates are localised and won't interfere with other bug fixes/feature implementations. 

# Step 3: Diagnose the Issue

Create an external R file to run tests on your implementation. It is recommended that you name this file in a related way to the issue (for example `#203.R` using the example from above).

If you want to be extra cautious, make a copy of the function(s) that you are adjusting such that the original is preserved (though any adjustments can be easily reversed via GitHub Desktop). 

Take note locally on your diagnosis of the issue. Include the affected functions, any errors that are raised, what lines may need to be adjusted and specific variables which may be subject to change. 

The use of print statements and breakpoints will aid in determining whats needs adjusting and where these adjustments need to be made.

You can access your local versions of the function(s) you are working on via:

```
setwd("path/to/your/local/build/mixOmics/R")
devtools::load_all()
````

# Step 4: Implement the changes

Once the problem has been properly diagnosed/scoped out, go ahead and implement what you believe will work. It is recommended to make incremental adjustments. Have a few different tests which you can use to determine if your adjustments are only affecting the components and/or plots that you are wanting to change. This is especially important if you are adjusting any `internal` function. These are used by a variety of functions, including those unrelated to your bug/feature. 

Make sure you add comments for any adjustments you make within the functions!

# Step 5: Generate tests for the change

Navigate to the `/mixOmics/tests/testthat` folder. Open any test files which relate to the functions you have adjusted (or create a new `R` file if one doesn't yet exist). Here, add new `test_that` statements which mean that the code you have adjusted is tested against values or classes which you know to be the correct output. This ensures that your implementation remains stable in future `mixOmics` updates, keeps the coverage of our package to a sufficient level and that what you have implemented is correct.

# Step 6: Local checks 

Now for potentially the most crucial part. Assuming you are set up with a `Rproject` (see [here](...) if not), navigate to the "Build" window in RStudio. Use the "Test Package" button (or `Ctrl + Shift + T`) - see directly below:

![image](https://user-images.githubusercontent.com/60872845/160728906-ba2c2a89-99cb-42fd-8fec-1da815385f4c.png)

This will run all the tests found within `/mixOmics/tests/testthat`, including those which you have just added. You must ensure that there are 0 failed and skipped tests and ideally 0 warnings. If there are any warnings, ensure that these are not related to your bug fix (other Pull Requests may have caused these). Obviously, if the warning is related to your implementation then rectify it. If not, make note of the warning and move on. 

# Step 7: Documentation Update

If you have added, removed or adjusted any function or its parameters, the documentation *must* reflect these changes. Ensure that you have `roxygen` set up and ready to go (see [here](...) if not). You will see large commented chunks above most functions which follows [this structure](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html). Adjust these comments as necessary, keeping things as clear and concise as possible. 

**Important Note: do NOT adjust the `.Rd` files within `/mixOmics/man`!**

Once you have made all the required updates to the documentation, navigate back to the "Build" section in RStudio and hit the "Document" button (see directly below) or use `Ctrl + Shift + D`. You will see that the `NAMESPACE` file, as well as any you adjusted, are written with your changes.

![image](https://user-images.githubusercontent.com/60872845/160733209-7fde4e09-48b1-4f0d-8bd7-2a60b61965ba.png)

Next, navigate to `/mixOmics/inst/README_WhatsNew.Rmd`. Add a small note regarding what you have implemented/fixed. Then open `/mixOmics/inst/README.Rmd`, knit that document and ensure no errors are raised.

# Step 8: Pull Request

Open GitHub Desktop and review all the changes you have made. Ensure you haven't left any stray `print()` statements laying around. Once you're happy with it, push to the remote origin and open a pull request (PR). Name the PR "Fix for Issue #203", "Enhancement for Issue #203" or "Feature Implementation for Issue #203" depending on what your PR is for. Use your notes from your diagnosis and implementation to adequately describe your thought process, what changes you have made and why you made said changes. If appropriate, include a `reprex` of the new code running to show how your adjustment affects the performance of the package. 

Assign yourself to the PR, add the appropriate label and link the Issue under the "Development" section. Do NOT add a reviewer or add this to a project.

Once the PR is active, it will run through a series of GitHub actions which ensures the compatibility and functionality of your PR with the master branch. This will take ~30 minutes, so get started on something else while you wait.

If any of these actions fail, explore what went wrong. Sometimes the action will fail for reasons unrelated to your PR (for instance, one of the installed plugins is depreciated or updated). The main actions to check are "Session Info', "Check" and "Show tetsthat output", as well as the coverage. 

Assuming no actions failed (or if one did, it is not relevant to your implementation), then assign @aljabadi to review your PR.

# Step 9: Merging

If you have been given the all clear, you can merge the PR into the base branch. All adjustments you made on the issue branch will now be reflected within the master branch. Nice work!

# Step 10: Notify users

If this issue has been raised by a `mixOmics` user on either the discourse forum or GitHub, make sure you notify them via their post that you have implemented the change. If it is not being deployed onto Bioconductor for a while, let them know that they can install your fix via:

`devtools::install_github("mixOmicsTeam/mixOmics")`

If you have not merged the fix but you still want the user to access the updated functions, tell them to use the following call:

`devtools::install_github("mixOmicsTeam/mixOmics", ref = github_pull("204"))`

Assuming that your Pull Request is #204 for Issue #203. Make sure you include the correct PR number in the above line.