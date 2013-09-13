* [WizarDroid's Maven Dependency](Build-and-Usage#wizardroid-on-maven-central-repository)
* [Build from source with Gradle](Build-and-Usage#build-from-source-with-gradle)
* [Include WizarDroid as a sub Gradle module](Build-and-Usage#including-wizardroid-as-a-sub-gradle-module)
* [Download pre-compiled binary](Build-and-Usage#download-pre-compiled-binary)
* [Configuring Proguard to work with WizarDroid](Build-and-Usage#Configuring-Proguard-to-work-with-WizarDroid)

WizarDroid build is done via Gradle. As of Google I/O 2013, Android has a [new build system](http://tools.android.com/tech-docs/new-build-system/user-guide) mechanism via [Gradle](http://www.gradle.org/), replacing Ant/Maven.


## WizarDroid on Maven Central Repository

### Gradle

If you are already using Gradle to build your project then this is going to be very easy. Just include the following in your project's `build.gradle` and WizarDroid library will be downloaded automatically from Maven Central repository.

    repositories {
        mavenCentral()
    }

    dependencies {
        compile 'org.codepond:wizardroid:1.0.0'
    }

### Maven

Unfortunately, there is no easy way to include WizarDroid dependency in `pom.xml` without some manual work beforehand. Since WizarDroid uses the latest _support-library-v4 r18_ which is not available in Maven Central Repository. (Tutorial coming soon...)

## Build from source with Gradle

###WARNING

Referencing Android libraries `.aar` files locally in Gradle via `compile files('libs/library-name.aar')` is **NOT** yet supported by Gradle. See [reported issue](https://code.google.com/p/android/issues/detail?id=55863) for more details. Currently, there are two options: 

1. The easiest way is to reference WizarDroid via the [Maven Central dependency](Build-and-Usage#wizardroid-on-maven-central-repository) 
2. Include WizarDroid as [sub module](Build-and-Usage#including-wizardroid-as-a-sub-gradle-module)

### Prerequisites

1. Download and install [Gradle 1.7+](http://www.gradle.org/docs/current/userguide/installation.html)
2. Download and install [Maven 3+](http://maven.apache.org/download.cgi) (*Not sure if this is needed*)
3. Configure [ANDROID_HOME](http://books.sonatype.com/mvnref-book/reference/android-dev-sect-config-build.html) environment variable 
4. Install [Android Support Repository](http://developer.android.com/tools/support-library/setup.html) in _Android SDK Manager_

Run `gradle assemble` from the project's root folder.

This will build the library in `.aar` format and then place it in `wizardroid/build/libs`. You can then copy it from there to your project's `libs` folder and reference it from your project. 

### Gradle local file dependency
To reference it with Gradle you need to add the following to your project's _build.gradle_:

	dependencies {
		compile files('libs/wizardroid.aar')
	}

### Including WizarDroid as a sub Gradle module

You can include `wizardroid` folder as a sub-module of your project. See [Google's tutorial](http://tools.android.com/tech-docs/new-build-system/user-guide#TOC-Dependencies-Android-Libraries-and-Multi-project-setup) if you are unfamiliar with how to set up a multi-module Gradle project. 

First, make sure you fulfil the [prerequisites](Build-and-Usage#prerequisites). Then, there are 3 files which you need to modify to look like these:

**project-root-dir/settings.gradle**:

	include ':wizardroid'
	include ':app-dir'


**project-root-dir/build.gradle**:

	
	buildscript {
	    repositories {
	        mavenCentral()
	    }
	    dependencies {
	        classpath 'com.android.tools.build:gradle:0.5.+'
	    }
	}
	
	allprojects {
	    version = "1.0.0"
	    group = "com.example"
	}
	
	subprojects {
	    repositories {
	        mavenCentral()
	    }
	}

**project-root-dir/app-dir/build.gradle**:

	apply plugin: 'android'
	
	android {
	    compileSdkVersion 18
	    buildToolsVersion "18.0.1"
	
	    defaultConfig {
	        minSdkVersion 14
	        targetSdkVersion 18
	    }
	}
	
	dependencies {
	    compile 'com.android.support:support-v4:18.0.0'
	    compile project(':wizardroid')
	}


## Download pre-compiled binary

**Please read the [WARNING](build-and-usage#warning) before you continue.**

Download the pre-compiled WizarDroid AAR from [SourceForge](https://sourceforge.net/projects/cpwizardroid/) and reference it from your project. [Check out](Build-and-Usage#Gradle-local-file-dependency) how reference it with Gradle.

## Configuring Proguard to work with WizarDroid

To get WizarDroid working with Proguard, you will need to add the following to your proguard file:

	#Wizardroid
	-keepnames class * { @org.codepond.android.wizardroid.ContextVariable *;}