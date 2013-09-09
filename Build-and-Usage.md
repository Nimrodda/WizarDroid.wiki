# ![WizarDroid logo](http://s16.postimg.org/5zo7z6ib5/wizardroid_icon.png)WizarDroid

* [Overview and License](Getting-started)
* Build and Usage
* [Simple wizard tutorial](Simple-Wizard-Tutorial)
* [Creating Custom Wizard Layout](Creating-Custom-Wizard-Layout)
* [Advanced wizard tutorial](Advanced-Wizard-Tutorial)
* [WizarDroid Context](WizarDroid-Context)
* [API Documentation](API-Documentation)

---
# Build and Usage

### Gradle
Build is done using [Gradle](http://www.gradle.org/) (as of Google I/O 2013: Android new build system). [Learn more](http://tools.android.com). 

**NOTE: [ANDROID_HOME](http://books.sonatype.com/mvnref-book/reference/android-dev-sect-config-build.html) environment variable MUST be set for Gradle build to work.**

Run the following from the project's root folder:

    gradle assemble

This will build the library in AAR format and then place it in __wizardroid-core/build/libs__. Right now, the only option available is to copy this file to a "libs" folder under your project's root folder (for instance). 

*Once WizarDroid is released, it will also be available on Maven Central Repository through the following Gradle dependency:*

    compile 'org.codepond.android.wizardroid:wizardroid-core:1.0.0' 

Otherwise, in case you build your project with Gradle, you can include the source code as it is under your project's "libs" folder and update the dependency in both __settings.gradle__ and __build.gradle__ as follows:

__Settings.gradle__:

    include ':libs:wizardroid-core'


__Build.gradle__:

    dependencies {
        compile 'com.android.support:support-v4:18.0.0'
        compile project(':libs:wizardroid-core')
}

**NOTE:** In order to use Android support-library-v4 in Gradle you have to install '__Android Support Repository__' in Android SDK Manager.

### SourceForge
Download the pre-compiled WizarDroid AAR from [SourceForge](https://sourceforge.net/projects/cpwizardroid/).
