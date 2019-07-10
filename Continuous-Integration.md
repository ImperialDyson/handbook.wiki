The handbook is configured with continuous integration. This means that whenever changes are made, these changes are reflected in the online version of the handbook automatically, without any individual needing to deploy an update.

The flow of software works as follows.

1. An editor makes an edit on the source material for the handbook and then saves the file. This file is saved locally on their computer.

1. The editor is happy with a few changes to a few files and decides to **commit** them to their local repository. The editor uses a git UI such as GitHub Desktop and now the changes are committed to the local copy of the repository.

1. The local copy is then synced with the remote, GitHub repository so that they hold the same information. The editor does this by *pushing* the commits. (This step is sometimes done at the same time as the previous step - creating a commit).

1. Now that the commits have been pushed to GitHub (from the editors local files), everything happens automatically.

   ReadtheDocs (a third party service) is webhooked to the GitHub handbook repository. Whenever new commits are triggered, ReadtheDocs is informed, and it runs the Sphinx commands to build the static website in HTML. RTD then hosts these static files on their website (replacing the previous version of those files).

   When someone navigates to the handbook URL, in the background their request is rerouted to the RTD servers, which serves up the latest HTML site.