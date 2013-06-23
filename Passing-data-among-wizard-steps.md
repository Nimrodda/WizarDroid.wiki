One of the core functions of a wizard framework is to allow passing of data among steps. In WizarDroid this can be achieved very easily. In this tutorial we will set up a simple form which will span among several steps. This tutorial source code is available [here](https://github.com/Nimrodda/WizarDroid/tree/master/wizardroid-sample).

### @ContextVariable annotation

This annotation tells WizarDroid that the annotated field should be persisted in the Wizard Context. This context remains even if the wizard was paused or destroyed.

To pass data among wizard steps, simply annotate the fields you wish to pass on with _@ContextVariable_. For example:

    public class FormStep1 extends WizardStep {

        @ContextVariable
        private String firstname;
        @ContextVariable
        private String lastname;

WizarDroid will then persist these fields in the Wizard Context, which will be available for all steps in the running wizard. The persisted fields are referred to as **Context Variables**.

In order to access a **Context Variable**, create an identical field in the target step. The value of this field will be bound automatically by WizarDroid. In this case our target step will look like this:

    public class SummaryStep extends WizardStep {

        @ContextVariable
        private String firstname;
        @ContextVariable
        private String lastname;

**IMPORTANT: Currently WizarDroid supports only the persistence of primitive types (Int, Short, Char, String, Boolean, Long, Double, Byte, Float) and complex types which implement Serializable or Parcelable.**