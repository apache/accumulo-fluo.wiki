All contributions to [Accismus][2] should be reviewed by a collaborator and pass mvn verify.  Code reviews will be done via commenting on pull request.  Pull request from a collaborator should be reviewed by another collaborator.  Below is a possible workflow.
  
 1. create an [issue][1] that describes the work 
 2. fork [Accismus][2]
 3. create a branch named Accismus-&lt;issue number&gt;
 4. do work and commit to your branch
 5. if your branch becomes stale, rebase it to master
```
git checkout master
git pull
git checkout mybranch
git rebase master
# follow instructions to resolve conflicts
git push -f
```
 4. after doing work and commits, rebase to the minimum number of commits
 5. push Accismus-&lt;issue number&gt;
 6. send a pull request to merge Accismus-&lt;issue number&gt; into master


[1]: https://github.com/keith-turner/Accismus/issues
[2]: https://github.com/keith-turner/Accismus
