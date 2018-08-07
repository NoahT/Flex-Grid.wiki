## Setup through Git Bash

First, make sure that [Git Bash](https://git-scm.com/downloads) is installed.

In order to setup Flex-Grid through this repository, run the following commands in Git Bash:

````
git clone https://github.com/NoahT/Flex-Grid.git
cd Flex-Grid
````

After cloning the repository, any styling options are done through the files in the `./css/` folder. The files inside of this folder are the only files needed in order to use the Flex-Grid framework.
- Open the compiled <i>.css</i> file located in `./css/bem-grid-system.css`.
- In order to use the given files, a <i>\<meta\></i> tag should be added inside of the <i>\<head\></i> tag of any HTML document. This is done in order to change the initial viewport size to allow for responsive design.
- Alongside the <i>\<meta\></i> tag, link the <i>.css</i> file as a referenced stylesheet like so:

````
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" type="text/css" href="./css/bem-grid-system.css">
````

Alongside the previous file is a sourcemap file located at `./css/bem-grid-system.css.map`. If desired, this file can be used for troubleshooting the original <i>.scss</i> files in the folder located at `./scss/`.

## Setup through [NPM](https://www.npmjs.com/package/scss-flexbox-grid)

Before setting up through NPM, make sure that [NPM](https://www.npmjs.com/get-npm) is installed.

After installing, run the following snippets inside of the destination folder:

````
npm init
npm install --save-dev scss-flexbox-grid
````

(If a `package.json` file is already initialized, then the first snippet is not necessary.)

It is preferred to keep Flex-Grid as a development dependency. However, this can be changed if necessary. Since Flex-Grid is a lightweight framework, it does not come with any added modules.

- After adding the Flex-Grid module, link to the compiled <i>.css</i> file for use. The target file is located inside of the `./css/` folder.
- Alongside this, a <i>\<meta\></i> tag should be added inside of the <i>\<head\></i> tag of any HTML document. This is done in order to ensure the media queries used in the <i>.css</i> file works as expected. The markup needed for these steps is as follows:

````
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" type="text/css" href="./css/bem-grid-system.css">
````