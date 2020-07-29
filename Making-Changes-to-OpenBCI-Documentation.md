Welcome to the Documentation wiki! This document will explain how to suggest, create, and push changes to docs.openbci.com.

Requirements:
- Latest NodeJS + NPM (https://nodejs.org/en/download/)
- Visual Studio Code (https://code.visualstudio.com/download)
- GitHub Desktop. This includes Git and helps with seeing changes. (https://desktop.github.com)
- Know how to use Markdown formatting (.md files)
- Know how to Push/Pull/Pull Request using Git/GitHub


## Getting Started

1. Fork the OpenBCI Documentation Repo https://github.com/OpenBCI/Documentation.
1. Clone this to your local machine.
1. Open the containing folder using Visual Studio Code.
1. Press Command+\` or Control+\` to open up the Terminal in Visual Studio Code.
1. Type `cd website`
1. Type `npm install`
1. Type `npm start`
1. You have now built and run the Docs website on your local machine! Now, let's try to make a change.

## Making a change to the Docs
1. Change local branch to `master`
1. `git remote add upstream https://github.com/OpenBCI/Documentation.git`
1. `git fetch --all`
1. `git merge upstream/master`. You have just fetched recent changes from the upstream master branch!
1. Create a new branch from your `master` branch. Example: `my-fix-1`. This can be done using Git commands, GitHub Desktop, or VSCode.
1. Find the Doc you would like to change, these are found in the `docs` folder.
1. Make your changes using Markdown format. More advanced changes can involve in-line HTML (e.g. dropdown section).
1. Commit your change.
1. Review your change using VSCode or GitHub Desktop, then Push your change.
1. In your web browser, go to https://github.com/OpenBCI/Documentation/pulls and make a pull request asking to merge your `my-fix-1` branch into the upstream `master` branch.
1. Maintainers will review this PR.

## Pushing to the live site
1. Once approved, a maintainer will then manually push these changes to the live site. In the future, we may use CI/CD to automate this.
1. On Mac, while working directly with the `upstream/master` branch, type `export GIT_USER=USERNAME; npm run publish-gh-pages`. Please put your GitHub username in place of `USERNAME`.
1. This will trigger the site to be built and published to the gh-pages branch. All done!

___

### Important files for the website:
`siteConfig.js`
- Controls the site header and main formatting. It is written in JavaScript.
`sidebars.json`
- Controls the pages sidebars.
`Footer.js`
- Controls the footer of the website.

### How to add a new Doc
Make a new markdown file in the docs folder. Make sure it has the .md extension.
Add these lines at the top of the file:
```
id: “A short id name”
title: “The title of the document. This will appear on the sidebar and as the title of the document”
```
Go to the sidebars.json file and add the file to the documentation sidebar. It should be filepathFromDocs/idname e.g. "01GettingStarted/GettingStartedLanding"

### Special Markdown Formatting

To add images to the docs the formatting is (make sure the folder names don’t have spaces):
```
\![imageID](assets/folderName/imageName.extension)
```

Example:
```
\!\[SWITCH UP\](assets/GanglionImages/ganglion_SW_UP.png)
```
 
To link to another document in the docs the formatting is:
```
\[name\](pathFromDocs/File_name.md)
```

Example:
```
\[Spec Overview\](03Ganglion/02-Ganglion.md)
```

To link to a specific header in a document(If the subtitle has spaces add “-”):
```
\[name\](pathFromDocs/File_name.md#subtitle)
```

Example:
```
\[Spec Overview\](03Ganglion/02-Ganglion.md##push-button)
```

