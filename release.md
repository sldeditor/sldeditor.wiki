This document describes the release procedure for the SLD Editor.

## Run Units and Integration Tests
Make sure the unit tests pass, by typing:

    mvn clean tests

Make sure the integration tests pass, by typing:

    mvn clean install -P IntegrationTests

## Create a Release Branch
The release process involves a couple changes to the repository: updating the version number in several `pom.xml` files and adding a changelog.  In order to make these release-related changes, create a branch in your SLD Editor clone.  Note that all the examples below use 0.2.0 as the release version (and 0.1.0 as the previous release).  You'll want to use the appropriate version numbers for the release you're working toward.

    git checkout -b release-v0.2.0 master

## Create a changelog
Create a changelog for all merges to master since the previous release. You'll want to create a log for all changes since the previous release and name the resulting file like the target release.

Edit the resulting changelog file with any summary notes or special upgrade considerations.

You can extract the upgrade considerations from the [`changelog/upgrade-notes.md`](https://github.com/robward-scisys/sldeditor/tree/master/changelog/upgrade-notes.md) file, by looking at any upgrade notes since the previous release.

If the [`changelog/upgrade-notes.md`](https://github.com/robward-scisys/sldeditor/tree/master/changelog/upgrade-notes.md)
file does not already have a header for the current release, create a header with the version number (e.g. `### v0.2.0`).

Commit your changes:

    git add changelog
    git commit -m 'Changelog for v0.2.0'

## Update `pom.xml`

Update the version number in `pom.xml` to reflect the target release.  Create a commit for this change as well.

* `/pom.xml`
<pre><code>
    &lt;!-- =========================================================== --&gt;
    &lt;!-- Project Description --&gt;
    &lt;!-- =========================================================== --&gt;
    &lt;groupId&gt;com.sldeditor&lt;/groupId&gt;
    &lt;artifactId&gt;sldeditor&lt;/artifactId&gt;
    &lt;version&gt;0.2.0-SNAPSHOT&lt;/version&gt;
</code></pre>

* `/modules/application/pom.xml`
<pre><code>
    &lt;!-- =========================================================== --&gt;
    &lt;!-- Parent POM --&gt;
    &lt;!-- =========================================================== --&gt;
    &lt;groupId&gt;parent&lt;/groupId&gt;
      &lt;groupId&gt;com.sldeditor&lt;/groupId&gt;
      &lt;artifactId&gt;sldeditor&lt;/artifactId&gt;
      &lt;version&gt;0.2.0-SNAPSHOT&lt;/version&gt;
      &lt;relativePath&gt;../../pom.xml&lt;/relativePath&gt;
    &lt;groupId&gt;/parent&lt;/groupId&gt;
</code></pre>

## Merge the Release Branch
Create a pull request and merge the release branch. This allows for any final review of upgrade notes or other parts of the changelog.

## Tag
Tag the release.  In a working copy of the sldeditor repo:

    # tag the latest from sldeditor/master
    git tag -a v0.2.0 -m '0.2.0'

    # push the tag
    git push --tags sldeditor

### Github issues

Move all open issues that are in the current milestone to the next one if needed. Close out the milestone and create a milestone for the next release.