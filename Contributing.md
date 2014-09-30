All contributions to [Fluo][2] should be reviewed by another collaborator and pass mvn verify.  Code reviews will be done via commenting on pull request.

### Contribution Workflow
 
* Create an [issue][1] that describes the work.
* Fork [Fluo][2]
* Create a branch named `fluo-<issue#>`
```
git checkout -b fluo-<issue#>
```
* Do work and commit to your branch.
* If your branch becomes stale, rebase it to master.
```
git checkout master
git pull upstream master
git checkout mybranch
git rebase master
# follow instructions to resolve conflicts
git push -f
```
* When ready create pull request, rebase to the minimum number of commits. For help, see this [tutorial](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html). When squashing commits in the branch you are currently in, the following can also be useful (taken from [stackoverflow](http://stackoverflow.com/questions/5189560/squash-my-last-x-commits-together-using-git)):
```
# Reset the current branch to the commit just before the last 12:
git reset --hard HEAD~12

# HEAD@{1} is where the branch was just before the previous command.
# This command sets the state of the index to be as it would just
# after a merge from that commit:
git merge --squash HEAD@{1}

# Commit those squashed changes.  The commit message will be helpfully
# prepopulated with the commit messages of all the squashed commits:
git commit
```
* Push your branch `fluo-<issue#>` to your fork
* Send a pull request to merge `fluo-<issue#>` into master
* Another collaborator will review your pull request and add any comments to your code.
 * Reviewers should make comments at bottom of the pull request or in "Files Changed".  Avoid commenting on commits as these comments will disappear if the branch is rebased as rebasing generates new commits for the pull request.
 * Push any changes from the review to the branch as new commits so the reviewer only needs to review new changes.
 * Repeat this process until a reviewer comments with a +1.
* When the review process is finished, all commits on the branch of the pull request should be rebased into one by the developer.  The reviewer should then merge the pull request.
[1]: https://github.com/fluo-io/fluo/issues
[2]: https://github.com/fluo-io/fluo

### Mailing list
Fluo has a public mailing list which can be joined by sending an email to ```fluo-dev+subscribe@googlegroups.com```. Fluo discussion regarding issues and pull requests should remain on GitHub.  This email list is for announcing releases, organizing meet ups, or any discussion that doesn't make sense for GitHub.  

### Coding guidelines
* Make sure your imports look like the block below. This can be done using ```Window -> Preferences -> Java -> Organize Imports``` in Eclipse and ```Preferences -> Code Style -> Java -> Imports``` in Intelli-J.
```
java.
javax.
<blank line>
<all other non-static imports in alphabetical order>
<blank line>
<static imports in alphabetical order>
```  
* Use the diamond operator. 
* Configure Eclipse to provide warnings (Edit ```Preferences -> Java -> Errors/Warnings```) for the following:
 * Redundant type arguments (1.7 or higher)
 * Missing @Override annotations
 * Potential resource leak

