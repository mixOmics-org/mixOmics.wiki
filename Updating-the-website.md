This page will outline all the required info if the [website](mixOmics.org) needs to be updated.

# Initial set up

Firstly, while the mixOmicsTeam has a repo for the website, it is outdated and depreciated. You will find all the most up to date files at the following repo: [Max-Bladen/updated-mixOmics-site-pages](https://github.com/Max-Bladen/updated-mixOmics-site-pages)

If you are going to make any changes to the website, you need an authorised account for the WordPress backend of the site. If you do not have one, speak with Kim-Anh and she will organise this for you.

# Updated a website page

## Step 1

Navigate to the `.Rmd` file corresponding to the page you want to adjust. The folder and file naming structure mimics the site closely.

## Step 2

Make the desired adjustments to the `.Rmd` file. If these adjustments are purely related to the text or code, move onto the next step. 

If a figure you are updating uses code similar to the following:

`<img src="http://mixomics.org/wp-content/uploads/2022/01/sPLS-Liver-Toxicity-Case-Study-Network-Plot.jpg" alt="newplot" style="max-width: 80%; display: block; margin: auto;"/>`

then move down to the below section "Updating a figure via WordPress".

If you are adjusting the code of any Case Study in a significant way, make the changes then move down to the below section "Updating a Case Study R File".

## Step 3

Once all the text, code and figures are adjusted, knit your document to ensure that it look and reads the way you want it to. 

## Step 4

Open the `index.Rmd` file. You will see four code chunks. You will need to adjust a few things:

* In the second chunk, ensure you set your working directory (`setwd()`) to where you have your updated website files (locally). 
* In the third chunk, set you username and login as follows: `options(WordpressLogin = c( "username" = "password" )) `.
* In the fourth chunk, set the `input` parameter to the file path of the file you have updated. Set the `title` parameter to the desired page name when on the site. Leave the remaining parameters as is.

Run these four code chunks in order.

## Step 5

Assuming you didn't receive any errors, you will see a 4-6 digit number printed in the console. This means your `.Rmd` will be an accessible page on the website.

## Step 6

Navigate to the WordPress backend of the site. You'll find your page under *Pages > Drafts*. Review it to make sure its all good. 

Once you are sure it is adequate, navigate to *Pages > Published* and delete the version of the page to be replaced. Go back to *Drafts* and publish the new one. Find your new page under *Published*, click "Quick Edit" and adjust the parent to be the page which it is nested under.

Note two exceptions to assigning a parent page:
* For *Methods > N-Integration > Multi-Omics > DIABLO*, make sure the parent stays undefined and the url to the page is `http://mixomics.org/mixdiablo/`
* For *Methods > mixMC > mixMC Methodology*, make sure the parent stays undefined and the url to the page is `http://mixomics.org/mixmc/`

## Step 7

In WordPress, navigate to *Appearance > Menus*. On the left, add your new page to the menu and ensure the old one is removed (likely highlighted in red). Move your new page from the bottom of the menu to the same position as the old one. Click "Save Menu" and you're done. Nice one!

# Updating a figure via WordPress

1. Produce the plot you want in RStudio and save it externally (keep it located near the associated `.Rmd`). 
2. Navigate to *Media > Add New* in WordPress. Upload your plot while simultaneously deleting the old version.
3. Open the file in WordPress once uploaded and copy the "File URL". Paste this URL into the `src` parameter in the relevant line in the `.Rmd`. In other words, place the link into where the underlines are in the following line:
`<img src = "___" alt="newplot" ... >`

# Updating a Case Study R File

1. Set your working directory to where the `.Rmd` file is located. With the sPLS Case Study as an example, run the following code in the console:
* `knitr::purl("path/to/files/Case Studies/MultiOmics/sPLS/sPLS Liver Toxicity Case Study.Rmd")`
2. You will see a `.R` file produced in your working directory. This is all the R code and none of the text from the `.Rmd`. This allows users to recreate and follow along with the case studies easily. 
3. Zip this `.R` file up by itself.
4. Navigate to *Media > Add New* in WordPress. Upload your zip while simultaneously deleting the old version.
5. Open the file in WordPress once uploaded and copy the "File URL". 
6. Go to the top of the Case Study `.Rmd` and look for the "R script" section. Paste the file URL in the hyperlink within this section. 