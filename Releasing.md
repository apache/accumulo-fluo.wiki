 1. Branch master (or the current snapshot) and call the branch version#-RC#
 2. Verify all tests pass 
 3. Go through github and create a CHANGES file to document each ticket #, type of ticket, and description.
 4. Prepare the release: ```mvn release:prepare -Prelease``` 
 5. Perform the release: ```mvn release:perform -Prelease```
 6. Rename the created tag in git to version#-rc#. This should be the released version in the pom.
 6. The artifacts will be staged in nexus OSS. Send a message to the devs to let them know a release is staged. 
 7. Give enough time (Apache recommends 72 hours) for everyone to check out the distribution tarball from Sonatype OSS and verify signatures, hashes, functional tests, etc...
 8. Upon a successful consensus, release the artifacts in Sonatype OSS so that they get published in Maven Central. 
 9. Rename tag (delete/add) version#-rc# to version#
 10. Merge RC branch into master (or the next snapshot branch. The version should have been adjusted by the mvn:release plugin already).
 11. Delete RC branch
