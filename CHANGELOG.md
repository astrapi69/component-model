## Change log
----------------------

Version 3-SNAPSHOT
-------------

CHANGED:

- this version needs Java 25, which makes it a new major version; 2.1 is the last one for Java 17
- update of gradle to new version 9.9.4
- update of gradle plugins: lombok to version 9.8.3, spotless to 8.12.0, version-catalog-update to 1.1.3, and versions
  to 0.67.0 under its new id 'io.github.ben-manes.versions'
- update of dependency lombok to new version 1.18.48, which is needed at compile time only
- update of test dependency junit-jupiter to version 6.1.3
- releases go to Maven Central through the Central Portal, as in the rest of the family: the
  `com.gradleup.nmcp` plugin uploads, the maintainer releases each deployment in the Portal, and a
  `RELEASE-*` tag runs `publish.yml`, which signs with the signing subkey that the secret
  `GPG_KEY_ID` names. An upload leaves only from CI, a release only from its tag; a half-configured
  key and a release without a key are refused. The OSSRH staging API settings, the switch that held
  the checksums to md5 and sha1, and the Makefile targets `central-upload`, `central-list`,
  `central-upload-repository`, `central-drop`, `publish` and `release` are gone; `make tag-release`
  refuses a SNAPSHOT version and asks for `CONFIRM=yes` (#17)
- the javadoc jar holds no web fonts any more, which made it about 4 MB larger; the pages use the fonts of the system

FIXED:

- an application on the module path starts without Lombok: the module descriptor required it at run time, although it
  is needed at compile time only and no POM names it

Version 2.1-SNAPSHOT
-------------

ADDED:

- new libs.versions.toml file for new automatic catalog versions update

CHANGED:

- update gradle to new version 8.8
- update of gradle-plugin dependency 'io.freefair.gradle:lombok-plugin' to new version 8.6
- update of gradle-plugin dependency 'com.github.ben-manes.versions.gradle.plugin' to new version 0.51.0
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' to new version 7.0.0.BETA1
- update of test dependency junit-jupiter to new version 5.11.0-M2

Version 2
-------------

ADDED:

- new class module-info.java that provides this library as a module

CHANGED:

- update of JDK to newer version 17
- update gradle to new version 8.3
- update of gradle-plugin dependency 'io.freefair.gradle:lombok-plugin' to new version 8.3
- update of gradle-plugin dependency 'com.github.ben-manes.versions.gradle.plugin' to new version 0.48.0
- update of gradle-plugin dependency 'com.diffplug.spotless:spotless-plugin-gradle' to new version 6.21.0
- moved all model classes to new package 'io.github.astrapi69.component.model.*'

Version 1
-------------

ADDED:

- new CHANGELOG.md file created
- new model classes for checkable, radio and select components
- new model class download files
- new enum for the visibility state of a component

Notable links:
[keep a changelog](http://keepachangelog.com/en/1.0.0/) Don’t let your friends dump git logs into
changelogs
