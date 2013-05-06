This page is created as a linked wiki at present as it is anticipated that multiple edits will be required. Comments, questions, edits, etc are welcome.

The user guide describes how to checkout CABLE from your own branch, following making a copy of the trunk or a tagged version (tagged versions are just copies of the trunk at significant points). Lets consider the scenario that i am working with a copy of CABLE that i checked out from my branch in December 2012. i have made a few alterations, some committed, some not. i find a bug and promptly notify cable_help. cable_help tersely replies that the bug was fixed in January 2013, and also that many other things occurred between January and May. They tell me to update my code. Great - but how? What about all of my changes?

1. svn commit all your work. Not absolutely necessary, but makes life much simpler.

2. svn update. To bring the .svn/ links in your working copy into sync with the repository. Does nothing to your code, unless you have uncommitted changes to a specific version of a file which is not the latest in your branch.

3. svn merge /trunk. where represents the root of the repository (as described in the user guide).

Subversion remembers the history of your working copy.
