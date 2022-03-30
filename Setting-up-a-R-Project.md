# Initiating an R Project

It will make your life much easier if you set up a `.Rproj` file. This gives you access to the "Build" tab within RStudio and integrates the Git framework to your local version of the `mixOmics` package. Here's how to set it up:

1. Clone the `mixOmics` repo to your local machine via the "Code" button on the main page (make sure you are set to the "master" branch).

![image](https://user-images.githubusercontent.com/60872845/160741027-79e919d3-9826-4a18-a4cd-f075c637d26f.png)

2. Once this is set up as a local repo, open RStudio. Open File > New project and click "Existing Directory"

3. Navigate to the local repo and click "Create Project", name it `mixOmics.Rproj` and... voilà! 

Note that once you push your branches from you local repo to the origin, you won't see your `.Rproj` on GitHub. This is due to the `.gitignore` file - so don't adjust this at all!

