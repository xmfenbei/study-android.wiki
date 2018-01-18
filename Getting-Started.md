## Create an Android Project
This lesson shows you how to create a new Android project with `Android Studio` and describes some of the files in the project.

1. In the Welcome to Android Studio window, click `Start a new Android Studio project`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/01.png)

Or if you have a project opened, select `File > New Project`.

2. In the `Create New Project` window, enter the following values:
* `Application Name`: "HelloWorld"
* `Company Domain`: "xmfb.com"

You might want to change the `Project location`. Also, if you want to write a Kotlin app, check the `Include Kotlin support` checkbox. Leave the other options as they are.

3. Click `Next`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/02.png)

4. In the `Target Android Devices` screen, keep the default values and click `Next`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/03.png)

5. In the `Add an Activity to Mobile` screen, select `Empty Activity` and click `Next`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/04.png)

6. In the `Configure Activity` screen, keep the default values and click `Finish`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/05.png)

After some processing, Android Studio opens the IDE.
![](https://github.com/xmfenbei/topic-images/blob/master/android/06.png)

Now take a moment to review the most important files.

First, be sure the Project window is open (select `View > Tool Windows > Project`) and the Android view is selected from the drop-down list at the top of that window. You can then see the following files:

* `app > java > com.xmfb.helloworld > MainActivity`: This is the main activity (the entry point for your app). When you build and run the app, the system launches an instance of this [Activity](https://developer.android.com/reference/android/app/Activity.html) and loads its layout.

* `app > res > layout > activity_main.xml`: This XML file defines the layout for the activity's UI. It contains a [TextView](https://developer.android.com/reference/android/widget/TextView.html) element with the text "Hello world!".

* `app > manifests > AndroidManifest.xml`: The [manifest file](https://developer.android.com/guide/topics/manifest/manifest-intro.html) describes the fundamental characteristics of the app and defines each of its components.

* `Gradle Scripts > build.gradle`: You'll see two files with this name: one for the project and one for the "app" module. Each module has its own build.gradle file, but this project currently has just one module. You'll mostly work with the module's build.gradle file to configure how the Gradle tools compile and build your app. For more information about this file, see [Configure Your Build](https://developer.android.com/studio/build/index.html).

## Run Your App


### Run on a real device
Set up your device as follows:
1. Connect your device to your development machine with a USB cable. If you're developing on Windows, you might need to install the appropriate USB driver for your device.

2. `Enable USB debugging` in the `Developer options` as follows.

Run the app on your device as follows:

1. In Android Studio, click the app module in the Project window and then select Run > Run (or click Run  in the toolbar).

2. In the `Select Deployment Target` window, select your device, and click `OK`.
![](https://github.com/xmfenbei/topic-images/blob/master/android/09.png)

![](https://github.com/xmfenbei/topic-images/blob/master/android/07.png)