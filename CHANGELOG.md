## Change log
----------------------

Version 2.2-SNAPSHOT
-------------

CHANGED:

- releases go to Maven Central through the Central Portal, as in the rest of the family: the
  `com.gradleup.nmcp` plugin uploads, the maintainer releases each deployment in the Portal, and a
  `RELEASE-*` tag runs `publish.yml`, which signs with the signing subkey that the secret
  `GPG_KEY_ID` names. An upload leaves only from CI, a release only from its tag; a half-configured
  key and a release without a key are refused. The OSSRH staging API settings, the switch that held
  the checksums to md5 and sha1, and the Makefile targets `central-upload`, `central-list`,
  `central-upload-repository`, `central-drop`, `publish` and `release` are gone; `make tag-release`
  refuses a SNAPSHOT version and asks for `CONFIRM=yes` (#17)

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
