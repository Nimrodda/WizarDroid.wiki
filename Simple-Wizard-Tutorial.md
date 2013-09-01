# ![WizarDroid logo](http://s16.postimg.org/5zo7z6ib5/wizardroid_icon.png)WizarDroid

* [Overview and License](Gettings-Started)
* [Build and Usage](Build-and-Usage)
* Simple wizard tutorial
* [Advanced wizard tutorial](Advanced-Wizard-Tutorial)
* [API Documentation](API-Documentation)

------

# Simple Wizard Tutorial

This tutorial demonstrates a simple case scenario where the wizard is only providing information in couple of steps.

    * The source code for this tutorial is available on GitHub under wizardroid-sample folder

* Set up the layout for the wizard
* Create a Fragment that inherits from **WizardFragment** and override *onSetup()* to define the wizard's flow
* Set up the layout for each step (or reuse the same layout and dynamically modify its content)
* Create your Wizard's steps by inheriting from **WizardStep**

###1.	Wizard Layout

**Notice**: The layout must have a **FrameLayout** which will act as our Step container.

	<?xml version="1.0" encoding="utf-8"?>
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent">
    
    <View   android:id="@+id/horizontal_line"
        android:layout_width="match_parent"
        android:layout_height="1dp"
        android:background="@android:color/darker_gray"
        android:layout_above="@+id/wizard_button_bar"/>
    
    <!-- Layout for wizard controls -->
    <LinearLayout
        android:id="@+id/wizard_button_bar"
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
    >
    <Button
        android:id="@+id/wizard_previous_button"
        android:text="@string/action_previous"
        android:enabled="false"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        style="?android:attr/borderlessButtonStyle"
    />
    <View
        android:layout_width="1dp"
        android:layout_height="match_parent"
        android:background="@android:color/darker_gray"
    />
    <Button
        android:id="@+id/wizard_next_button"
        android:text="@string/action_next"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        style="?android:attr/borderlessButtonStyle"
    />
    </LinearLayout>
    
    <!--
        **********************************************************************
        **You MUST have this FrameLayout as the container for wizard's steps**
        **********************************************************************
    -->
    <FrameLayout
        android:id="@+id/step_container"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_above="@+id/horizontal_line"/>

    </RelativeLayout>

###2.	Creating the wizard by inheriting from WizardFragment

	public class TutorialWizard extends WizardFragment {

	    //You must have an empty constructor according to Fragment documentation
	    public TutorialWizard() {
	    }
	    /**
	     * Binding the layout and setting buttons hooks
	     */
	    @Override
	    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
	        View wizardLayout = inflater.inflate(R.layout.wizard, container, false);
	        nextButton = (Button) wizardLayout.findViewById(R.id.wizard_next_button);
	        nextButton.setOnClickListener(this);
	        previousButton = (Button) wizardLayout.findViewById(R.id.wizard_previous_button);
	        previousButton.setOnClickListener(this);
	
	        return wizardLayout;
	    }
	
	    //You must override this method and create a wizard flow by
	    //using WizardFlow.Builder as shown in this example
	    @Override
	    public WizardFlow onSetup() {
	        return new WizardFlow.Builder()
	                .setActivity(this)                      //First, set the hosting activity for the wizard
	                .setContainerId(R.id.step_container)    //then set the layout container for the steps.
	                .addStep(TutorialStep1.class)           //Add your steps in the order you want them
	                .addStep(TutorialStep2.class)           //to appear and eventually call create()
	                .create();                              //to create the wizard flow.
	    }
	    
	    /**
	     * Triggered when the wizard is completed.
	     * Overriding this method is optional.
	     */
	    @Override
	    public void onWizardComplete() {
	        //Do whatever you want to do once the Wizard is complete
	        //in this case I just close the activity, which causes Android
	        //to go back to the previous activity.
	        getActivity().finish();
	    }
	
	    @Override
	    public void onClick(View v) {
	        switch(v.getId()) {
	            case R.id.wizard_next_button:
	                //Tell the wizard to go to next step
                	wizard.goNext();
	                break;
	            case R.id.wizard_previous_button:
	                //Tell the wizard to go back one step
                	wizard.goBack();
	                break;
	        }
	        updateWizardControls();
	    }
	
		/**
		 * Updates the UI according to current step position
		 */ 
	    private void updateWizardControls() {
	        previousButton.setEnabled(!wizard.isFirstStep());
	        nextButton.setText(wizard.isLastStep()
	                ? R.string.action_finish
	                : R.string.action_next);
	    }
	}

Each Wizard inherits from WizardFragment and then have access to *wizard* field, which is the engine driving the wizard. The most important methods are *wizard.goNext()* and *wizard.goBack()* which control the flow of the wizard. [Learn more]().

###3.	Steps Layout

For simplicity, we will re-use the same layout for all the steps and dynamically change its content.


	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:orientation="vertical"
              android:layout_width="match_parent"
              android:layout_height="match_parent">

    <TextView
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:id="@+id/textView"
            android:layout_marginTop="10dp"
            android:textSize="20dp"/>
    </LinearLayout>

###4.    Creating the steps by inheriting from

**TutorialStep1**

	public class TutorialStep1 extends WizardStep {

        //Wire the layout to the step
        public TutorialStep1() {
        }
    
         //Set your layout here
        @Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
            Bundle savedInstanceState) {
            View v = inflater.inflate(R.layout.step_tutorial, container, false);
            TextView tv = (TextView) v.findViewById(R.id.textView);
            tv.setText("This is an example of Step 1 in the wizard. Press the Next " +
                       "button to proceed to the next step. Hit the back button to go back to the calling activity.");
    
            return v;
        }
    }

**TutorialStep2**

	public class TutorialStep2 extends WizardStep {
	
	    //You must have an empty constructor for every step
	    public TutorialStep2() {
	    }
	
	    //Set your layout here
	    @Override
	    public View onCreateView(LayoutInflater inflater, ViewGroup container,
	                             Bundle savedInstanceState) {
	        View v = inflater.inflate(R.layout.step_tutorial, container, false);
	        TextView tv = (TextView) v.findViewById(R.id.textView);
	        tv.setText("This is an example of Step 2 and also the last step in this wizard. " +
	                "By pressing Finish you will conclude this wizard and go back to the main activity." +
	                "Hit the back button to go back to the previous step.");
	        return v;
	    }
	}

**That's it!** Run the application and see how it's working.


This is just a very basic example of what you can do with WizarDroid.
Carry on to the next tutorial to learn you can create a form in multiple steps while WizarDroid handles persistence in the background. [Advanced Tutorial](Advanced-Wizard-Tutorial).
