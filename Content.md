Files present in this repository can be grouped in two categories: files used by Quarto and files used to describe the GitHub repository.

## Quarto files

- :page_facing_up: [`index.qmd`](https://github.com/biodiversitydata/quarto-template/blob/main/index.qmd): the content of the Quarto presentation (including configuration options).
- :file_folder: [`sections`](https://github.com/biodiversitydata/quarto-template/tree/main/sections): (optional) a folder used to store sections (`.qmd` files) of the Quarto presentation. These `.qmd` files must be linked in the [`index.qmd`](https://github.com/biodiversitydata/quarto-template/blob/main/index.qmd). Using sections is optional and all content of the presentation can be written in [`index.qmd`](https://github.com/biodiversitydata/quarto-template/blob/main/index.qmd).
- :file_folder: [`images`](https://github.com/biodiversitydata/quarto-template/tree/main/images): a folder used to store images for Quarto presentation. It contains also two subfolders:
  - :file_folder: [`readme`](https://github.com/biodiversitydata/quarto-template/tree/main/images/readme): images used in the [`README.md`](https://github.com/biodiversitydata/quarto-template/tree/main/README.md).
  - :file_folder: [`wiki`](https://github.com/biodiversitydata/quarto-template/tree/main/images/wiki): images used in the [Wiki](https://github.com/biodiversitydata/quarto-template/wiki).
- :file_folder: [`styles`](https://github.com/biodiversitydata/quarto-template/tree/main/styles): a folder used to store `.css` and `.scss` files defining the theme of the presentation ([`main.scss`](https://github.com/biodiversitydata/quarto-template/blob/main/styles/main.scss)).
- :file_folder: [`_extensions`](https://github.com/biodiversitydata/quarto-template/tree/main/_extensions): a folder used to store Quarto extensions used in the presentation. It contains two extensions: 
  - :file_folder: [`quarto-ext/fontawesome`](https://github.com/biodiversitydata/quarto-template/tree/main/_extensions/quarto-ext/fontawesome): a Quarto extension used to insert [Font Awesome](https://fontawesome.com/search) icons.
  - :file_folder: [`schochastics/academicons`](https://github.com/biodiversitydata/quarto-template/tree/main/_extensions/schochastics/academicons): a Quarto extension used to insert [Academicons](https://jpswalsh.github.io/academicons/) icons.


## Repository files

- :page_facing_up: [README.md](https://github.com/biodiversitydata/quarto-template/tree/main/README.md): the description of the repository.
- :page_facing_up: [LICENSE.md](https://github.com/biodiversitydata/quarto-template/tree/main/LICENSE.md): the license content (default CC BY 4.0).
- :page_facing_up: [_quarto.yml](https://github.com/biodiversitydata/quarto-template/blob/main/_quarto.yml): the Quarto configuration file used by the GitHub Action.
- :file_folder: [.github/](https://github.com/biodiversitydata/quarto-template/tree/main/.github): the folder used to store configuration files of GitHub Action (e.g. automatically render the `.qmd` files after a `git push`).
