![WizarDroid logo](http://s16.postimg.org/5zo7z6ib5/wizardroid_icon.png)WizarDroid is a lightweight Android library that addresses a feature that Android is surprisingly lacking - **Wizard Activities**. If you reached this page, rest assured **THERE IS NO BUILT IN WIZARD SUPPORT IN ANDROID** (as of writing this page).

WizarDroid is built on top of Android's [Fragments](http://developer.android.com/guide/components/fragments.html) and is compatible with Android API 9+ using Android [Support Library](http://developer.android.com/training/basics/fragments/support-lib.html). Its core features are state persistence, passing arguments between steps and simple API for controlling the flow of your application.

Let's say you have a step-by-step process in your app for filling up a form. The user moves from one screen to another and normally in the last step will see a summary and confirm the input. **If your flow is hardcoded, you are doing it WRONG!**. [Wondering why?](https://github.com/Nimrodda/WizarDroid/wiki/Introduction#why-do-i-need-it)

1.    [Why do I need it?](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#why-do-i-need-it)
2.    [How does it work?](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#how-does-it-work)
3.    [What can I do with it?](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#how-does-it-work)
4.    [Basic usage tutorial](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#creating-simple-step-by-step-wizard)
5.    [Installation and Download](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#installation)
6.    [License](https://github.com/Nimrodda/WizarDroid/wiki/Getting-started#license)

## Why do I need it?

*    **Scalability** - centralize your app's flow in one place using industry best practices; it's easier to modify afterward when needed and most important minimizes the chances to create new bugs in your app.

*    **Simplicity** - it's super easy to set up. Need to pass data from one step to another? piece of cake! no hard coding anymore!

*    **State Persistence** - whether the activity was paused or destroyed, WizarDroid knows where to continue.

*    **Seamless** - depending on another activity in your wizard? For instance, taking a picture? No problems, WizarDroid will continue the wizard from where it stopped once the supporting activity finished its job.

## How does it work?

WizarDroid is built on top of Android's [Fragments](http://developer.android.com/guide/components/fragments.html) and uses the [Support Library](http://developer.android.com/training/basics/fragments/support-lib.html) to ensure compatibility with devices that use Android API 9 and above. In the core of WizarDroid, it uses [FragmentManager](http://developer.android.com/reference/android/app/FragmentManager.html) to dynamically replace the Fragments i.e., the "Steps" displayed in the Activity.

You build your Wizard by creating an Activity which inherits from WizardActivity and steps by inheriting from WizardStep. Once those are done, you set up your wizard flow and give it a go! You don't need to worry about persisting your data from one step to another because WizarDroid **does that for you!**

By default WizarDroid has built in support for the phone's back button to go back to previous steps. It is up to you to define how the wizard progresses from one step to the next. For instance, one way would be to have a global Next button in the main activity's layout which will signal the wizard that the current step is complete and proceed to the next one. Otherwise, you can use it with Actionbarsherlock or whatever you want.

## Key features

*    No more hard coding the app's flow
*    [Easy to pass data between steps](https://github.com/Nimrodda/WizarDroid/wiki/Passing-data-between-wizard-steps)
*    Simple API to control app's flow
*    Wizard state persistence

## Creating simple step-by-step Wizard

The basic Wizard scenario:

1.	Create an Activity that inherits from WizardActivity
2.	Create your Wizard's steps by inheriting from WizardStep
3.	Once you've got your Wizard's steps ready, override onSetup() in your WizardActivity and create a new WizardFlow
4.	Last but not least, override onWizardDone() in your WizardActivity and do whatever you want to do once the Wizard reached the last step (typically, here you will call the activity's finish() method or return a result, etc.)

**1.	The Activity's Layout**

**Notice the FrameLayout which will act as our Step container.**

	<?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                  android:orientation="vertical"
                  android:layout_width="fill_parent"
                  android:layout_height="fill_parent">

        <!--
            **********************************************************************
            **You MUST have this FrameLayout as the container for wizard's steps**
            **********************************************************************
        -->
        <FrameLayout
                android:id="@+id/step_container"
                android:layout_width="match_parent"
                android:layout_height="wrap_content" />

        <!-- Button for signalling the wizard to proceed to the next step -->
        <Button
                android:id="@+id/next_button"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentBottom="true"
                android:layout_alignParentRight="true"
                android:text="Next" />
    </LinearLayout>

**2.	The Activity**

	public class TutorialWizard extends WizardActivity {

        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.wizard);
        }

        //You must override this method and create a wizard flow by
        //using WizardFlow.Builder as shown in this example
        @Override
        public void onSetup(WizardFlow flow) {
            flow = new WizardFlow.Builder()
                    .setActivity(this)                      //First, set the hosting activity for the wizard
                    .setContainerId(R.id.step_container)    //then set the layout container for the steps.
                    .addStep(TutorialStep1.class)                   //Add your steps in the order you want them
                    .addStep(TutorialStep2.class)                   //to appear and eventually call create()
                    .create();                              //to create the wizard flow.

            //Call the super method using the newly created flow
            super.onSetup(flow);
        }

        //Overriding this method is optional
        @Override
        public void onWizardDone() {
            //Do whatever you want to do once the Wizard is complete
            //in this case I just close the activity, which causes Android
            //to go back to the previous activity.
            finish();
        }
	}

**3.	Steps Layout**

**To make it simple, we will use the same layout for all the steps.**

**XML:**

	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                  android:orientation="vertical"
                  android:layout_width="match_parent"
                  android:layout_height="match_parent">

        <TextView
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"
                android:id="@+id/textView"/>
    </LinearLayout>

**Code:**

**TutorialStep1**

	public class TutorialStep1 extends WizardStep implements View.OnClickListener {

        //You must have an empty constructor for every tutorial_step
        public TutorialStep1() {
        }

        //Set your layout here
        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                                 Bundle savedInstanceState) {
            View v = inflater.inflate(R.layout.tutorial_step, container, false);
            TextView tv = (TextView) v.findViewById(R.id.textView);
            tv.setText("This is an example of Step 1 in the wizard. Click the Next " +
                    "button to proceed to the next tutorial_step. Hit your phone's back button to go back to the calling activity.");

            //Set listener for 'Next' button click
            //Note that we are setting OnClickListener using getActivity() because
            //the 'Next' button is actually part of the hosting activity's layout and
            //not the tutorial_step's layout
            Button nextButton = (Button) getActivity().findViewById(R.id.next_button);
            nextButton.setOnClickListener(this);
            nextButton.setText("Next");

            return v;
        }

        @Override
        public void onClick(View view) {
            //Do some work
            //...

            //And call done() to signal that the tutorial_step is completed successfully
            done();
        }
    }

**TutorialStep2**

    public class TutorialStep2 extends WizardStep implements View.OnClickListener {

        //You must have an empty constructor for every tutorial_step
        public TutorialStep2() {
        }

        //Set your layout here
        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                                 Bundle savedInstanceState) {
            View v = inflater.inflate(R.layout.tutorial_step, container, false);
            TextView tv = (TextView) v.findViewById(R.id.textView);
            tv.setText("This is an example of Step 2 and also the last tutorial_step in this wizard. " +
                    "By clicking Next you will go back to the main activity. Hit your phone back button to go back to the previous tutorial_step");
            //Set listener for 'Next' button click
            //Note that we are setting OnClickListener using getActivity() because
            //the 'Next' button is actually part of the hosting activity's layout and
            //not the tutorial_step's layout
            Button nextButton = (Button) getActivity().findViewById(R.id.next_button);
            nextButton.setOnClickListener(this);
            nextButton.setText("Finish");

            return v;
        }

        @Override
        public void onClick(View view) {
            //Do some work
            //...

            //And call done() to signal that the tutorial_step is completed successfully
            done();
        }
    }

**That's it!** Run the application and see how it's working.
Press the next button to go to the next step and press your phone's back button to go back one step.

This is just a very basic example of what you can do with WizarDroid.
Carry on to the next tutorial to learn how easy it is to [pass data between steps](https://github.com/Nimrodda/WizarDroid/wiki/Passing-data-between-wizard-steps).

Installation
------------

*    Maven

Put the following in your pom.xml file under the dependencies element:

    <dependency>
        <groupId>org.codepond.android.wizardroid</groupId>
        <artifactId>wizardroid-core</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </dependency>

*    Download the pre-compiled WizarDroid jar from [SourceForge](https://sourceforge.net/projects/cpwizardroid/).
*    Clone this GIT repository and build by yourself.

License
-------

You may use WizarDroid under the terms of [MIT License](https://github.com/Nimrodda/WizarDroid/blob/master/license).