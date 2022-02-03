Welcome to the journal-of-digital-history wiki!

## How to update the *News* in the home page
News on the [homepage](https://journalofdigitalhistory.org/en/) are items loaded from the JSON field in the [News](https://github.com/C2DH/journal-of-digital-history/wiki/News) wiki page.
Beware: as soon as the changes are committed to the wiki page, the journal website updates contents accordingly as Github doesn't provide wiki with * git branches*. Please check the JSON syntax of the whole block using one of the JSON linters available online, like e.g; [jsonlint](https://jsonlint.com/)

## How to update the *Guidelines* for the authors
The contents of the page [Guidelines for authors](https://journalofdigitalhistory.org/en/guidelines) are loaded from a dedicated notebook, [AuthorGuideline.ipynb](https://github.com/C2DH/jdh-notebook/blob/master/examples/Author_Guideline/AuthorGuideline.ipynb) on the `jdh-notebook` repository. 
Beware: as soon as the changes are committed on the `master` branch, the journal website updates contents accordingly. If you want to work on the guidelines without immediately publishing it, create a branch in the repository, test the notebook using the "preview notebook" page on the Journal website and submit a pull request.

### Note for the developers:
>We included the notebook url has been included in the [.env](https://github.com/C2DH/journal-of-digital-history/blob/develop/.env) file of the project as `REACT_APP_NOTEBOOK_GUIDELINES_URL` variable. If the file is renamed or moved place, just remember to update the env file.

## How to update the template used by the authors?

The .ipynb file for the template used by the authors is available at the following address: [author_guideline_template.ipynb](https://github.com/C2DH/template_repo_JDH/blob/main/author_guideline_template.ipynb).

This template path is referenced in the guidelines and belongs to a [template repository](https://github.com/C2DH/template_repo_JDH) that is used by the authors.

