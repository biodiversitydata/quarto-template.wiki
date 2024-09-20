## Prerequisites

If you want to render the slides locally, you need to install the following tools:

- [R](https://cran.r-project.org/) and [RStudio Desktop](https://posit.co/download/rstudio-desktop/)
- [Quarto CLI](https://quarto.org/docs/get-started/)

## Repository metadata

Some information must be adpated to fit your repository.

**Repository name and URL**

You have to change the repository name and URL:

- in the `README.md`
- in the header of the `index.qmd`

**Repository description**

Adapt the content of the `README.md` to better describe your repository.

**Title slide**

Change the content (title, subtitle, author and images) of the title slide in `sections/title-slide.qmd`. To change images, add new images in the `images/` folder. Two images are used:

- the `logo-affiliation.png` is used in the slide footer
- the `logo-title-slide.png` is used in the title slide

**License**

If you want to use a different license (default is CC BY 4.0), you have to change:

- the content of the `LICENSE.md` file
- the license badge in the `README.md`


## Editing slide content

The Quarto template splits the presentation (`index.qmd`) into sections (`.qmd` files stored in `sections/`)

## Rendering slides locally

To locally render the slides, open the `index.qmd` in RStudio and click on the button **Render**. This will create an `index.html` containing your presentation. Open the `index.html` in your favorite web browser to see the results.

## Updating online slides

...