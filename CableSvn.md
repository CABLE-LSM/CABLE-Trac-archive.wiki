This page is created as a linked wiki at present as it is anticipated that multiple edits will be required. Comments, questions, edits, etc are welcome.

The user guide describes how to checkout CABLE from your own branch, following making a copy of the trunk or a tagged version (tagged versions are just copies of the trunk at significant points). Prompting this page has been several occurrences where users need to update their code to include the interim trunk revisions.  

**Syncing/updating your working copy with trunk.**

Lets consider the scenario that I am working with a copy of CABLE that i checked out from my branch in December 2012. I have made a few alterations, some committed, some not. I find a bug and promptly notify cable_help. cable_help tersely replies that the bug was fixed in January 2013, and also that many other revisions have been made between January and May. They tell me to update my code. Great - but how? What about all of my changes?

1. *svn commit* all your work. Not absolutely necessary, but makes life much simpler.

2. *svn update*. To bring the .svn/ links in your working copy into sync with the repository. Does nothing to your code, unless you have uncommitted changes to a specific version of a file which is not the latest in your branch.

3. *svn merge https://trac.nci.org.au/svn/cable/trunk*. This will merge the contents of trunk/ into your current working directory. A useful option to *svn merge* for the more hesitant is *--dry-run*. This will show you exactly what *svn merge* proposes to do. Even if you forget you can always simply *svn revert* anyway, but it might just mean avoidable mess. 

Subversion has been recording the ancestry of your working copy/branch. It knows when it was copied from the trunk, when it was last synced with the trunk via a merger, and also what has occurred since. Therefore when instructed to merge the trunk, it only tries to merge the changes to the trunk that have occured since your latest "merge".

The detail in this last point is useful in understanding what *svn merge* actually does. Firstly there are various incantations of *svn merge*. The above is the simplest, and in general the most reliable way of merging. A more complicated incantation can be used to compare your file (for example) to the equivalent file in the trunk, spot the differences and try to merge from there. However, the above version of *svn merge* does not do this. More correctly we should write the above version as *svn merge [-r **a**:**b**]* where optionally we can specify the range of revisions (-r) from **a** to **b**. By default *merge* assumes **a** is the revision of your latest "merge" with the trunk, and **b** is the latest revision to the trunk (the HEAD). 

For example, *svn merge -r HEAD-1:HEAD ...*, would merge only the changes to the trunk that occurred in the last commit. For example, lets say this commit involved the tiny change to some file; on line 54 of changed from *x=1.1*, to *x=1.2*. So *svn merge* records this as the edit it will make to your file. Now some alternative scenarios - if you have not touched this file since last merging with the trunk (or initially copying) then the file will simply be updated, and *svn merge* will report so (U). if you then do an *svn status*, it will show this file has been modified. If you issue *svn diff* it will show you the line 54 in your file has changed from *x=1.1*, to *x=1.2*. You can commit this change or **svn revert file*. If you then do *svn commit' it will Subversion will record that you HAVE merged the trunk at this point, the fact that you didn't want this change is your business. Significantly next time you do a *merge*, it will not try to introduce this change again. This behaviour can be avoided if you also **svn revert'' the Subversion "property" file that records when a merge occurs.

If you have edited this file since last merging with the trunk then the file will be merged, and *svn merge* will report so (G). Assuming that your edits were not to line 54, then the merged file will simply contain both your edits and the new line 54. However, if you have edited line 54, then *svn merge* will report a **conflict**. There is nothing bad about a conflict. Subversion is simply opting out of automatically making the decision and so gives you the chance to do so (just follow the prompts). It has been encountered many times over, that






**Problems**

Potentially an endless number of problems can arise when merging. Guaranteed though, the more frequently you merge, the less likely you are to encounter any.


1. As stated above, Subversion knows when your working copy/branch was copied from the trunk, when it was last synced with the trunk via a merger. Problems can/do arise 




The 
