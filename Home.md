Welcome to the journal-of-digital-history wiki!

## How to create a Call For Papers CFP
Call for papers are notebooks stored in the [cfp](https://github.com/C2DH/jdh-notebook/tree/master/cfp) folder in the [jdh-notebook](https://github.com/C2DH/jdh-notebook) repo. The absolute url of the raw path is stored in the .env file as `REACT_APP_NOTEBOOK_CFP_BASE_URL` and uses our github proxy. 
Each folder **must** contain a notebook having the same name and usually contains ancillary assets, like the social media image for instance.
Open graph values are then stored in the notebook metadata:

```json
"metadata": {
  "authors": [],
  "jdh": {
   "helmet": {
    "og:description": "Special issue | Call for Papers",
    "og:image": "https://raw.githubusercontent.com/C2DH/jdh-notebook/master/cfp/history-of-the-web/socialmediacover.png",
    "og:title": "Web History of Society and Social Institutions (History Seeing Through the Web)",
    "twitter:card": "summary_large_image",
    "twitter:data1": "31 May 2022",
    "twitter:data2": "30 November 2022",
    "twitter:label1": "Deadline",
    "twitter:label2": "Full submissions due",
    "twitter:site": "@Journal_DigHist"
   }
  },
```
You can have a look at our [notebook for a special issue on the history of the Web](https://github.com/C2DH/jdh-notebook/blob/master/cfp/history-of-the-web/history-of-the-web.ipynb) to see how to structure a call for paper notebook.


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


## How to update the About and Terms of use page contents?

Contents are served via this wiki, resp. [About](https://github.com/C2DH/journal-of-digital-history/wiki/About) and [Terms Of Use](https://github.com/C2DH/journal-of-digital-history/wiki/Terms-Of-Use) pages. The titles and subheading of these pages are stored for the moment being in the `translations.json` file, but soon they'll move to the related wiki page.

## How To update the __events__ in the milestone section of the homepage?

The list of events is in the JSON field of the [Event](https://github.com/C2DH/journal-of-digital-history/wiki/Events) wiki page: 
<table><tr><td>
<img width="100%" alt="Screenshot 2022-03-22 at 11 34 11" src="https://user-images.githubusercontent.com/1181642/159462811-0d89e029-239e-4252-902d-af2657166e2d.png"></td>
<td><img width="100%" alt="Screenshot 2022-03-22 at 11 36 06" src="https://user-images.githubusercontent.com/1181642/159463102-234346b0-cb53-4b61-ac26-5cd0daf4b16e.png">
</div></td></tr></table>

Pay attention to the `scrollTop` property: this is the `offset` in px from the horizontal line. It changes its behaviour whether the `top` property is present, becoming the negative offset in px from the horizontal line.

The `title` property contains **html** code, so it is possible to add link using the `<a href=""></a>` tag.

https://docs.google.com/spreadsheets/d/1KDNVROeocQy2hwqsD_5aoc9imGbC5ytIKGKBIkNq1co/edit#gid=0