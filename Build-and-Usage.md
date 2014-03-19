* [Include WizarDroid as a sub Gradle module](Build-and-Usage#including-wizardroid-as-a-sub-gradle-module)
* [Configuring Proguard to work with WizarDroid](Build-and-Usage#configuring-proguard-to-work-with-wizardroid)

WizarDroid is built using [Gradle](http://www.gradle.org/). Learn more about it here: [new build system](http://tools.android.com/tech-docs/new-build-system/user-guide).

Include the following in your project's `build.gradle` and WizarDroid library will be downloaded automatically from Maven Central repository.

    repositories {
        mavenCentral()
    }

    dependencies {
        compile 'org.codepond:wizardroid:1.2.0'
    }

Alternatively you can Include WizarDroid as sub module. You can include `wizardroid` folder as a sub-module of your project. See [Google's tutorial](http://tools.android.com/tech-docs/new-build-system/user-guide#TOC-Dependencies-Android-Libraries-and-Multi-project-setup) if you are unfamiliar with how to set up a multi-module Gradle project. 

## Configuring Proguard to work with WizarDroid

To get WizarDroid working with Proguard, you will need to add the following to your proguard file:

	#Wizardroid
	-keepnames class * { @org.codepond.android.wizardroid.ContextVariable *;}