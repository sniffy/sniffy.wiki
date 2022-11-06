See https://github.com/sniffy/sniffy/wiki/Releasing-Sniffy---old-way for old way of releasing Sniffy

1. Merge develop into master `git checkout master && git merge develop && git push`
1. Update release notes
1. Update sniffy UI version in `pom.xml` if required
1. Remove SNAPSHOT from version in `pom.xml` of **ALL** modules and in `SnifferServlet.java`
1. `git commit -am 'version bumped to <VERSION>'`
1. `git push`
1. Wait for successfull build
1. Create a release and tag in GitHub
1.  Bump version in `pom.xml` of **ALL** modules
1.  Bump version in `Constants.java`
1.  Bump version in `SniffyServlet.java`
1. `mvn clean install`
1. `git commit -am 'Version bumped to <VERSION+1>-SNAPSHOT'`
1. `git push`