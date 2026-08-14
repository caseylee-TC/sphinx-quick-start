A writeup of what I learned and notes while going through the [Build your first project](https://www.sphinx-doc.org/en/master/tutorial/getting-started.html).

# Installing Sphinx

The best practice is to install Sphinx in a virtual environment folder so that it does not contaminate other folders with a global install.
1. Create a folder in File Explorer.
2. Open Command Prompt/Terminal and navigate to the folder.
3. Turn on the virtual environment.
  ```
  python -m venv .venv
  ```
4. Activate the virtual environment (for Windows)
  ```
  .venv\Scripts\activate.bat
  ```
5. Navigate into the venv folder.
6. Run the installation command.
  ```
  python -m pip install sphinx
  ```
7. Verify that Sphinx has been installed with this command:
  ```
  sphinx-build --version
  ```

# Creating the documentation file structure

When in the virtual environment (```(.venv)```) and in the venv folder. Run this command:
  ```
  sphinx-quickstart docs
  ```
  There will be a string of questions that will appear while the file structure is being created that will populate the ```config.py``` file. 
  
  This will create the documentation file structure that will contain the following directories/folders:
  ```
  docs
├── build
├── make.bat
├── Makefile
└── source
   ├── conf.py
   ├── index.rst
   ├── _static
   └── _templates
  ```

# Building a doc

To build a doc, navigate to the ```docs``` folder while in the virtual environment (```(.venv)```), and run the ```make``` command

```
make <html/epub/pdf>
```

# The config.py file
This file is stored in ```<root directory>/docs/source``` and controls the extensions and theme of the build output.

# The index.rst file
This file is stored in ```<root directory>/docs/source``` and is where you set the ```toctree``` for the other pages/.rst files for the website.

# Themes
Themes need to be installed in the virtual environment (```(.venv)```), and added to the ```config.py``` file.

# Deploying a Sphinx project online

## GitHub Pages
You can deploy a Sphinx project on GitHub pages, but it will require a few things in the repo:

### A workflow yml file stored in ```.github/workflows```
The ```sphinx.yml``` file in the tutorial does not work and causes errors when it is building. So use this corrected template instead:

```
name: Sphinx Documentation Deployment

on:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'  # Fixed: was python-python

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install sphinx sphinx furo

      - name: Build Sphinx HTML
        run: |
          sphinx-build -b html docs/source/ docs/build/html  # Fixed: corrected paths

      - name: Bypass Jekyll Engine (Create .nojekyll)
        run: |
          touch docs/build/html/.nojekyll  # Updated to match new build path

      - name: Deploy to GitHub Pages
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          folder: docs/build/html  # Updated to match new build path
          branch: gh-pages
```
(The important thing to note is the ```Bypass Jekyll Engine``` section because if it not bypassed, it would prevent the ```_static``` and ```_templates``` folder from being imported.

### The following file structure

You can get this file structure in the GitHub repo by importing these files, note the lack of the ```build``` folder from the ```sphinx-quickstart``` command):
  ```
    docs
    ├── make.bat
    ├── Makefile
    └── source
       ├── conf.py
       ├── index.rst
       ├── <any other .rst files to be included in the website>
       ├── _static
       └── _templates
 ```
