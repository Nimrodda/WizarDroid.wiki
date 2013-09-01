# ![WizarDroid logo](http://s16.postimg.org/5zo7z6ib5/wizardroid_icon.png)WizarDroid

* Overview and License
* [Build and Usage](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#installation)
* [Simple wizard tutorial](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#creating-simple-step-by-step-wizard)
* [Advanced wizard tutorial]()
---

# Overview

WizarDroid is a lightweight Android library, developed by CodePond.org, that addresses a feature that Android is surprisingly missing, Wizards.
WizarDroid is built on top of Android's [Fragments](http://developer.android.com/guide/components/fragments.html) and is compatible with Android API 9+ using Android [Support Library](http://developer.android.com/training/basics/fragments/support-lib.html).

Let's say you have a step-by-step process in your app for filling up a form. The user moves from one screen to another and normally in the last step will see a summary and confirm the input. **If your flow is hard-coded, you are doing it WRONG!**.

### Key advantages:

* Compatible with other libraries such as [ActionBarSherlock](http://actionbarsherlock.com/)
* Support for nested fragments
* Wizard's flow is defined in one place and can be maintained easily
* Step context is persistent and passed between steps automatically using reflection
* Simple API for controlling wizard's flow in runtime 


### How does it work?

WizarDroid is built on top of Android's [Fragments](http://developer.android.com/guide/components/fragments.html) and uses the [Support Library](http://developer.android.com/training/basics/fragments/support-lib.html) to ensure compatibility with devices that use Android API 9 and above. In the core of WizarDroid, it uses [FragmentManager](http://developer.android.com/reference/android/app/FragmentManager.html) to dynamically replace the Fragments i.e., the "Steps" displayed in the Activity.

You build your Wizard by creating a **Fragment** which inherits from **WizardFragment** and steps by inheriting from **WizardStep**. Once those are done, you set up your wizard flow and give it a go! You don't need to worry about persisting your data from one step to another, because WizarDroid **does that for you!**

It is up to you to define the wizard's UI controls and call WizarDroid API accordingly. For instance, one way would be to have a global Next button in the main wizard fragment's layout which will signal the wizard that the current step is complete and proceed to the next one. Otherwise, you can use it with Actionbarsherlock or whatever you want.



# License

You may use WizarDroid under the terms of [MIT License](https://github.com/Nimrodda/WizarDroid/blob/master/license).