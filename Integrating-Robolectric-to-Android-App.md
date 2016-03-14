Running tests on an Android emulator or device is slow. Robolectric is a unit test framework that de-fangs the Android SDK jar so you can test-drive the development of your Android app. Tests run inside the JVM on your development machine.

Robolectric allows a test style that is closer to black box testing, making the tests more effective for refactoring and allowing the tests to focus on the behavior of the application instead of the implementation of Android. 

To test-drive your application using Robolectric, the first step is to add `junit` and `robolectric` as dependencies in your `app/build.gradle`:

``` gradle
dependencies {
    ...
    compile 'junit:junit:4.12'
    compile "org.robolectric:robolectric:3.0"
}
```

Once it is added and sync is completed, you can create test files. Test files should be added to `app/src/test/<package name>` directory. Let's start by creating a test file for `MainActivity` (assuming your main activity class is `MainActivity`! Or change the name accordingly)

``` java
@RunWith(RobolectricGradleTestRunner.class)
@Config(constants = BuildConfig.class)
public class MainActivityTest {
    MainActivity mainActivity;

    @Before
    public void setup() {
        mainActivity = Robolectric.setupActivity(MainActivity.class);
    }

    @Test
    public void passingTest() {
        Assert.assertTrue(true);
    }
}
```

This test creates and activity and does nothing with it. The file also contains a sample assertion which always passes. Now, run the tests from command line:

``` bash
./gradlew clean test
```

As the number of files grow, test files also increases and it will be difficult to manage everything under a single directory. One approach to solve this problem is to group your classes into subdirectories. This also helps to maintain the source files better:

<img src="https://raw.githubusercontent.com/multunus/android-sample-app/master/images/directory_structure.png" width="350">

#### Encrypt the Keystore File

First, you need to encrypt the keystore file. You can use `openssl` (`sudo apt-get install openssl`) to encrypt the file as follows:

``` bash
openssl enc -in app/androidsample.jks -out app/androidsample.enc -e -aes256 -k "<key>"
```

assuming that the key file name is `androidsample.jks` and it resides in your `app` directory. Move the key file (`app/androidsample.jks`) out of the repository and commit the encrypted file ([app/androidsample.enc](https://github.com/multunus/android-sample-app/blob/master/app/androidsample.enc)).

Add the signing configuration to `app/build.gradle`:

``` gradle
signingConfigs {
  release {
    try {
      storeFile file(System.getenv("SAMPLE_KEY_FILE"))
    }
    catch (Exception ex) {}
    keyAlias System.getenv("SAMPLE_KEY_ALIAS")
    storePassword System.getenv("SAMPLE_STORE_PASSWORD")
    keyPassword System.getenv("SAMPLE_KEY_PASSWORD")
  }
}

buildTypes {
  release {
    ...
    signingConfig signingConfigs.release
  }
}
```

Make sure to give all the values as environment variables, so that they are not exposed in the repository.

[to be continued]