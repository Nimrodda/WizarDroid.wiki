* [Quick intro to Android's new build system - Gradle](gradle---androids-new-build-system)
* [Download pre-compiled binary](sourceforge)
* WizarDroid's Maven Dependency
* Build from source with Gradle

### Gradle - Android's new build system

WizarDroid build is done via Gradle. As of Google I/O 2013, Android has a [new build system](http://tools.android.com/tech-docs/new-build-system/user-guide) mechanism via [Gradle](http://www.gradle.org/), replacing Ant/Maven.



### WizarDroid on Maven Central Repository

**Gradle:**
Include the following in your _build.gradle_:

    repositories {
        mavenCentral()
    }

    dependencies {
        compile 'org.codepond.android.wizardroid:wizardroid-core:1.0.0'
    }

**Maven:**
Unfortunately, there is no easy way to include WizarDroid dependency in `pom.xml` without some manual work beforehand. (Tutorial coming soon...)

### Build from source with Gradle

**Pre-requisites**

1. Download and install [Gradle 1.7+](http://www.gradle.org/docs/current/userguide/installation.html)
2. Download and install [Maven 3+](http://maven.apache.org/download.cgi)

**NOTE: [ANDROID_HOME](http://books.sonatype.com/mvnref-book/reference/android-dev-sect-config-build.html) environment variable MUST be set for Gradle build to work.**

Run `gradle assemble` from the project's root folder.

This will build the library in `.aar` format and then place it in _wizardroid-core/build/libs_. You can then copy it from there to your project's `libs` folder, in case your project build isn't done with Gradle. 

Otherwise, in case you build your project with Gradle, you can include `wizardroid-core` folder as a subproject of your project's and update the dependency in both _settings.gradle_ and _build.gradle_ as follows:

*settings.gradle*:

    include ':wizardroid-core'


**Build.gradle**:

    dependencies {
        compile project(':wizardroid-core')
}

**NOTE:** WizarDroid depends on _support-library-v4_ r18. In order to successfully built WizarDroid, you have to install '_Android Support Repository_' in [Android SDK Manager](http://developer.android.com/tools/support-library/setup.html). 

### SourceForge
Download the pre-compiled WizarDroid AAR from [SourceForge](https://sourceforge.net/projects/cpwizardroid/).