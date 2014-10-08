 1. Branch master (or the current snapshot) and call the branch nextVersion#-SNAPSHOT
 2. Verify all tests pass 
 3. Go through github and create a CHANGES file to document each ticket #, type of ticket, and description.
 4. Prepare the release: ```mvn release:prepare``` 
 5. Perform the release: ```mvn release:perform```
 6. Rename the created tag in git to version#-rc# (a branch could work instead of a tag but the point is to remove the release tag because the codebase has not been released yet). This new branch/tag should have the non-snapshot version in the poms.
 6. The artifacts will be staged in nexus OSS. Send a message to the devs to let them know a release is staged. 
 7. Give enough time (Apache recommends 72 hours) for everyone to check out the distribution tarball from Sonatype OSS and verify signatures, hashes, functional tests, etc... Sonatype OSS does have it's own validation of the artifacts which includes verifying a valid GPG signature, though I do not believe it verifies that it belonged to a trusted committer so that'll need to be done by other committers.
 8. Upon a successful consensus, release the artifacts in Sonatype OSS so that they get published in Maven Central. 
 9. Create the released tag with released version # from the rc branch/tag.
 10. Delete RC branch/tag
 11. Use ```javadoc:aggregate``` to create javadocs in ```target/site/apidocs``` and publish them to the site. This will generally be done for both the full docs and the api module.
