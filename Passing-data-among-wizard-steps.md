# Introduction

One of the core functions of a wizard framework is to allow passing of data among steps. In WizarDroid this can be achieved very easily. In this tutorial we will set up a simple form which will span among several steps. This tutorial source code is available [here](https://github.com/Nimrodda/WizarDroid/tree/master/wizardroid-sample).

## @ContextVariable annotation

In order to pass data among wizard steps, simply annotate the fields you wish to pass on with _@ContextVariable_. For example:

    public class FormStep1 extends WizardStep {

        @ContextVariable
        private String firstname;
        @ContextVariable
        private String lastname;

WizarDroid will then automatically persist these fields in the Wizard Context, which will be available for all steps in the running wizard. The persisted fields are referred to as **Context Variables**.
