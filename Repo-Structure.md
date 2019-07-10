The repository has the following structure. Anything that has not been commented should just be left alone and ignored.

```
.
├── .DS_Store
├── .editorconfig                     
├── .git/                               
├── .gitignore                          # This file set which files git should ignore
├── .vscode/                            # Directory is used for vscode editor configuration
├── LICENSE                             # The file that sets out the repo license
├── Makefile
├── README.md                           # The repo readme - shown on the repo homepage
├── _templates/                         # Directory used for custom theming of pages
├── requirements.txt                    # Set all the software requirements needed to build the docs
└── source
    ├── _build
    │   └── html                        # This is where the site files are generated to
    ├── _static/                        # This is where all images/files are stored
    ├── about-handbook.rst
    ├── academic-support.rst
    ├── ace-workshop-facilities.csv
    ├── appendix.rst
    ├── assessment.rst
    ├── computers.rst
    ├── conf.py                         # The configuration file for the sphinx build
    ├── feedback.rst
    ├── general-information.rst
    ├── index.rst
    ├── key-contacts.rst
    ├── professional-development.rst
    ├── school-comms.rst
    ├── school-spaces.rst
    ├── storage-space.rst
    ├── students/                       # A different subspace for student-maintainable pages
    │   ├── advice-centre.jpg
    │   ├── clubs.jpg
    │   ├── dessoc.rst
    │   ├── icah.png
    │   ├── icu-president.png
    │   ├── imperial-college-union.rst
    │   ├── rep-log.rst
    │   ├── rep-networks.png
    │   └── reps.rst
    ├── welcome.rst
    └── years.rst
```