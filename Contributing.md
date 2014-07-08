All contributions to [Accismus][2] should be reviewed by a collaborator and pass mvn verify.  Code reviews will be done via commenting on pull request.  Pull request from a collaborator should be reviewed by another collaborator.  Below is a possible workflow.
  
 1. Create an [issue][1] that describes the work.
 2. Fork [Accismus][2]
 3. Create a branch named `Accismus-<issue#>`
 4. Do work and commit to your branch.
 5. If your branch becomes stale, rebase it to master.
```
git checkout master
git pull
git checkout mybranch
git rebase master
# follow instructions to resolve conflicts
git push -f
```
 6. When ready create pull request, rebase to the minimum number of commits. For help, see this [tutorial](http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html).
 7. Push your branch `Accismus-<issue#>` to your fork
 8. Send a pull request to merge `Accismus-<issue#>` into master

[1]: https://github.com/keith-turner/Accismus/issues
[2]: https://github.com/keith-turner/Accismus
