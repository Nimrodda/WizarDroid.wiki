**1. [Calling `notifyCompleted(boolean)` throws an exception.](https://github.com/Nimrodda/WizarDroid/issues/44)**

Make sure that you're calling this method in the correct event. For instance, I got a few reports were the developer called this method from `EditText#onTextChanged()`, which is fired after **each and every** key pressed, instead of calling it once from `EditText#afterTextChanged()`.

**2. [I get a `NullPointerException` while trying to `findViewById` from a wizard step](http://stackoverflow.com/questions/24748965/how-to-inflate-a-view-from-a-fragment)**

This issue occurs if you have a layout xml file named `wizard.xml` in your project and are trying to inflate it in the wizard step. WizarDroid already has a layout file named `wizard.xml`, which will cause it to collide with yours. This will change in future releases.