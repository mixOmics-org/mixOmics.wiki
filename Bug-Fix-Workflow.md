This page will outline the workflow of implementing a fix for a bug noted by you or a `mixOmics` user. Note that there will be similarities to the [Feature Implementation/Enhancement Workflow](https://github.com/mixOmicsTeam/mixOmics/wiki/Feature-Implementation-Enhancement-Workflow) but please read both.

# Step 1: GitHub Issue

Check that the 'bug' label has been applied and make sure you (or another contributor) has been assigned. Ensure that the issue has been added to the `mixOmics-development` Project and placed in an appropriate column.

### If a user has generated the Issue:

The first step is to evaluate the user generated Issue. Check that the description correctly and succinctly outlines the issue. Ensure that there is `reprex` generated code chunk(s) which display what specifically is causing the issue (with the `sessionInfo()` included). While users may have suggestions as to how to fix it, do not take this on face value. The optimal user submitted GitHub Issue looks something like [this](https://github.com/mixOmicsTeam/mixOmics/issues/164).

If the user has neglected the template available, copy the template and fill it out yourself within a comment under the initial Issue post. An example of this can be found [here](https://github.com/mixOmicsTeam/mixOmics/issues/192). In the case where you cannot reproduce the issue (and hence cannot include a `reprex` of the situation) tag the user and request that they:

* check their version of `mixOmics` and `R`,
* if they are out of date, to update them,
* include a follow up post using the template - emphasising the inclusion of `reprex` generated code chunks.

Then apply the "awaiting-user" label and wait for a reply. Move onto other things in the mean time

### If you have noticed a bug OR pug reported on the [Discourse Forum](https://mixomics-users.discourse.group/):

In this is the case, then you will need to generate a GitHub Issue. _**Follow the template!**_ This most important part of this is producing a `reprex` of the issue. If submitted via the discourse forum and you are unable to reproduce it, make the same requests to the user as listed above.

# Step 2: Create a branch

Within GitHub desktop, create a branch. For instance, if this is GitHub Issue #203, name the branch 'issue-203'. Ensure that this branch is active whenever making adjustments in relation to this bug, such that all updates are localised and won't interfere with other bug fixes/feature implementations. 

# Step 3: Diagnose the bug

Create an external R file to run tests and to diagnose the bug. It is recommended that you name this file in a related way to the issue (for example `#203.R` using the example from above). The use of print statements and breakpoints will aid in determining _where_ the issue is occurring and _what_ is causing it. If you want to be extra cautious, make a copy of the function(s) that you are adjusting such that the original is preserved (though any adjustments can be easily reversed via GitHub Desktop). 

Take note locally on your diagnosis of the issue. Include the affected functions, any errors that are raised, what lines may need to be adjusted and specific variables which may be problematic. 

You can access your local versions of the function(s) you are working on via:

```
setwd("path/To/Your/Local/Build/mixOmics/R")
devtools::load_all()
````

# Step 4: Implement the bug fix

Once the problem has been properly diagnosed, go ahead and implement the fix that you believe will work. It is recommended to make incremental adjustments. Have a few different tests which you can use to determine if your adjustments are only affecting the components and/or plots that you are wanting to change. This is especially important if you are adjusting any `internal` function. These are used by a variety of functions, including those unrelated to you bug. 

# Step 5: Local checks 

Now for potentially the most crucial part. Assuming you are set up with a `Rproject` (see [here](...) if not), navigate to the "Build" window in RStudio. Use the "Test Package" button (or `Ctrl + Shift + T`) - see directly below:

![image](https://user-images.githubusercontent.com/60872845/160728906-ba2c2a89-99cb-42fd-8fec-1da815385f4c.png)

This will run all the tests found within `path/To/Your/Local/Build/mixOmics/tests/testthat`. You must ensure that there are 0 failed and skipped tests and ideally 0 warnings. If there are any warnings, ensure that these are not related to your bug fix (other Pull Requests may have caused these). Obviously, if the warning is related to your implementation then rectify it. If not, make note of the warning and move on. 
