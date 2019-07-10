In this guide, you will be taken from no installation on your computer, to viewing the docs locally.

## Overview

All the source material for the handbook is stored in [a GitHub repository](https://github.com/ImperialDyson/handbook). GitHub simply stores a 'cloud' copy of the repository, and when you work on the source material, you'll be working on your local copy (offline on your computer). To synchronise changes between your offline local copy and the GitHub version you need to *push* your changes. Changes that are made on your local copy are not 'official' until they are pushed to the GitHub version.

Any changes that exist on the GitHub copy of the repository that aren't yet on your local copy need to be *pulled*. For more explanation and guidance on understanding Git and GitHub, I strongly recommend [this YouTube series](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV) which explains it very well.

1. Check your GitHub account is set as a collaborator on the repository.

1. Download a git management software. For beginners, [GitHub Desktop](https://desktop.github.com) is recommended. Alternatively, for regulars, [Sourcetree](https://www.sourcetreeapp.com) is the best free software.

1. Launch the application and sign into your GitHub account. Choose **Clone a repository from the internet**, and either use the GitHub search to filter for the **ImperialDyson/hanbook** repository, or use the following URL to clone:

   ```
   https://github.com/ImperialDyson/handbook.git
   ```

   Save the repository into a folder which is easy to access.

1. Now you have the files on your computer, you need a text editor to view them. One of the best text editors out there is [VS Code](https://code.visualstudio.com), however, it does not have a good extension for viewing `.rst` files. Since handbook is written with these files, its recommended you use [Atom](https://atom.io) to edit the `.rst` files.

1. When you have Atom installed, go to the settings screen and enter the Install menu. Search for `language-restructuredtext`. It is a package created by *Lukasa*.  
   
   If you go to your handbook repository folder on you computer, you should now be able the `index.rst` file in the `source/` directory with Atom. All of hte syntax should also be highlighted in a useful way.

1. Assuming you already have Python installed, you need to install Sphinx. It is best to follow the [Sphinx guide to installation](http://www.sphinx-doc.org/en/master/usage/installation.html) as it is very comprehensive. Make sure to follow *Installation from PyPI*.

1. You should now install the requirements for this particular build with the following command (you need to run the command from within the repo directory):

   ```
   pip3 install --user -r requirements.txt
   ```

   Then build the documentation with the command

   ```
   make html
   ```

   The site should have built without errors. The static files should be located in the `/source/_build/html/` directory.