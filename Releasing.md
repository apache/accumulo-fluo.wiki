 1. Branch master (or the current snapshot) and call the branch nextVersion#-SNAPSHOT
 2. Verify all tests pass 
 3. Go through github and create a CHANGES file to document each ticket #, type of ticket, and description.
 4. Prepare the release: ```mvn release:prepare``` 
 5. Perform the release: ```mvn release:perform```
 6. Create an RC tag (i.e `<version#>-<rc#>`) from the tag created by the release plugin (a branch could work instead of a tag but the point is to remove the release tag because the codebase has not been released yet). This new branch/tag should have the non-snapshot version in the poms.  The RC tag can be pushed to a fork for others to view.

  ```bash
  # Creates 1.0.0-beta-1-RC1 from 1.0.0-beta-1 
  git tag 1.0.0-beta-1-RC1 1.0.0-beta-1
  # Delete 1.0.0-beta-1
  git tag -d 1.0.0-beta-1
  # Push RC tag to fork
  git push origin 1.0.0-beta-1-RC1
  ```
 6. The artifacts will be staged in nexus OSS. Send a message to the devs to let them know a release is staged. 
 7. Give enough time (Apache recommends 72 hours) for everyone to check out the distribution tarball from Sonatype OSS and verify signatures, hashes, functional tests, etc... Sonatype OSS does have it's own validation of the artifacts which includes verifying a valid GPG signature, though I do not believe it verifies that it belonged to a trusted committer so that'll need to be done by other committers.
 8. Upon a successful consensus, release the artifacts in Sonatype OSS so that they get published in Maven Central. 
 9. Create a signed tag for release from the chosen RC tag and push to upstream repo

  ```bash
  # Create signed tag from RC2 tag
  git tag -s 1.0.0-beta-1 1.0.0-beta-1-RC2
  # Push signed tag to upstream repo
  git push upstream 1.0.0-beta-1
  ```

 10.  Attach Fluo tarball to GitHub release page.

 11. Remove all RC tags

  ```bash
  # Remove tag locally
  git tag -d 1.0.0-beta-1-RC1
  # Remove tag on fork
  git push --delete origin 1.0.0-beta-1-RC1
  ```
 12.  View the website [README][1] for instructions on how to generate Javadocs and documentation using released tag.  Submit PR to the website repo to publish.

[1]: https://github.com/fluo-io/fluo-io.github.io/blob/master/README.md