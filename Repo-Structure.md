The repository has the following structure. Anything that has not been commented should just be left alone and ignored. This structure is limited to 3 directories deep, and has omitted many of the common content files that exist in the source folder and subfolders. You are encouraged to explore the repository tree. Note that files/folders beginning with a dot are hidden by default.

```
.
├── .editorconfig               
├── .git/                               
├── .github                 # This directory stores GitHub related configuration
│   └── CODEOWNERS          # Sets who should be requested to review changes from external editors
├── .gitignore              # This file set which files git should ignore
├── .vscode/                # Directory is used for vscode editor configuration
├── build/                  # This is where the site files are generated to
├── LICENSE                 # The file that sets out the repo license
├── Makefile
├── README.md               # The repo readme - shown on the repo homepage
├── _templates/             # Directory used for custom theming of pages
├── requirements.txt        # Set all the software requirements needed to build the docs
└── source
    ├── _build/             # Ignore this directory
    ├── _static/            # This is where all images/files are stored
    ├── conf.py             # The configuration file for the sphinx build
    ├── index.rst
    ├── students/           # A different subspace for student-maintainable pages
    │   ├── dessoc.rst
    │   └── reps.rst
    └── <file>.rst          # Each page in the handbook has a name <file> (e.g. dessoc.rst) 
                            # that is referenced in the main index.rst file
```