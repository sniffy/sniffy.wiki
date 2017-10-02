## sniffy-ui

1. `git hf release start <VERSION>`
1. Remove SNAPSHOT from version in `package.json` and `pom.xml`
1. `grunt`
1. `git commit -am 'version bumped to <VERSION>'`
1. `git push`
1. Wait for successful [Travis build](https://travis-ci.org/sniffy/sniffy-ui)
1. `mvn clean install`
1. `git hf release finish <VERSION>`
1. `mvn clean deploy`
1. Go to [Sonatype OSS Nexus](https://oss.sonatype.org/) close and release the iosniffy repository
1. Bump version in `package.json` and `pom.xml`
1. `grunt`
1. `git commit -am 'Version bumped to <VERSION+1>-SNAPSHOT'`
1. `git push`

## sniffy

1. `git hf release start <VERSION>`
1. Update release notes
1. Update sniffy UI version in `pom.xml`
1. Remove SNAPSHOT from version in `pom.xml` of **ALL** modules and in `SnifferServlet.java`
1. `mvn clean test package javadoc:javadoc`
1. `git commit -am 'version bumped to <VERSION>'`
1. `git push`
1. Wait for successful [Travis build](https://travis-ci.org/sniffy/sniffy)
1. `mvn clean deploy -Psonatype-oss-release` - if it doesn't work build artifacts (`$ mvn clean package gpg:sign -Psonatype-oss-release`) and make a release manually as described [here](http://central.sonatype.org/pages/manual-staging-bundle-creation-and-deployment.html#bundle-creation). Or try a VPN
1. `git hf release finish <VERSION>`
1.  Upload release binaries to [bintray](https://bintray.com/sniffy/sniffy/sniffy/new/version)
1. Make a new [release on GitHub](https://github.com/sniffy/sniffy/releases)
1.  Bump version in `pom.xml` of **ALL** modules
1.  Bump version in `Constants.java`
1.  Bump version in `SniffyServlet.java`
1. `mvn clean install`
1. `git commit -am 'Version bumped to <VERSION+1>-SNAPSHOT'`
1. `git push`
 
## sniffy-demo

1. Update sniffy version in pom.xml
1. `git commit -am 'Sniffy version updated to <VERSION>'`
1. `git push`
1. `mvn clean install`
1. `docker build -t sniffyio/sniffy-demo:<VERSION> .`
1. `docker push sniffyio/sniffy-demo:<VERSION>`
1. Bump version in `pom.xml`
1. `git commit -am 'Version bumped to <VERSION+1>-SNAPSHOT'`
1. `git push`

## sniffyio.github.io

1. Extract `sniffy-documentation-<VERSION>-documentation.zip` to `docs/latest` folder
1. `git commit -am 'Documentation updated to <VERSION+1>-SNAPSHOT'`
1. `git push`