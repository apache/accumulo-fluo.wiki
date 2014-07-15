All contributions to [Accismus][2] should be reviewed by another collaborator and pass mvn verify.  Code reviews will be done via commenting on pull request.

Follow the workflow below to make a contribution:
 
* Create an [issue][1] that describes the work.
* Fork [Accismus][2]
* Create a branch named `Accismus-<issue#>`
* Do work and commit to your branch.
* If your branch becomes stale, rebase it to master.
```
git checkout master
git pull
git checkout mybranch
git rebase master
# follow instructions to resolve conflicts
git push -f
```
* When ready create pull request, rebase to the minimum number of commits. For help, see this [tutorial](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html).
* Push your branch `Accismus-<issue#>` to your fork
* Send a pull request to merge `Accismus-<issue#>` into master
* Another collaborator will review your pull request and add any comments to your code.
 * Reviewers should make comments at bottom of pull request or in "Files Changed".  Avoid commenting on commits as these comments will no longer appear in the pull request if the branch is rebased.  Rebasing generates new commits for the pull request.
[1]: https://github.com/keith-turner/Accismus/issues
[2]: https://github.com/keith-turner/Accismus
