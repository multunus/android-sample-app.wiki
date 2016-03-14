Generating a signed APK is never difficult in Android Studio. But you need to do a few extra steps to build an APK from Wercker since you are using a signing key, which you do not want to share with public. This page tells you how to use an encrypted signing key to build and generate signed APKS.

You have to create a signing keystore to create release APK. The easiest way to do this is, go to `Build > Generate Signed APK`. In the pop-up, click Next. Here you have an option to provide an existing keystore path or to create a new one:

<img src="https://raw.githubusercontent.com/multunus/android-sample-app/master/images/generate_signed_apk.png" width="350">

If you do not already have one, click on `Create New...` option and fill in the required data:

<img src="https://raw.githubusercontent.com/multunus/android-sample-app/master/images/create_new_keystore.png" width="400">

You can also create keystore using `keytool` command. Read more about it here: [Generate Keys](https://docs.oracle.com/javase/tutorial/security/toolsign/step3.html).

[to be continued..]