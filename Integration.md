## **Mypoolin SDK Integration Steps in Android Studio**



### Step 1. Download Repository
#### Gradle
Add this line to your **project level** `build.gradle` file in your studio project
> ```gradle
> buildscript {
>   repositories {
>      mavenCentral()
>   }
>}
> ```

Add this line to your **module level** `build.gradle` file in your studio project
> ```gradle
> compile 'com.mypoolin:sdk:2.1.2'
> ```
#### Maven
 > ```xml
 > <dependency>
 >     <groupId>com.mypoolin</groupId>
 >     <artifactId>sdk</artifactId>
 >     <version>2.1.2</version>
 > </dependency>
 > ```

### Step 2. Application Singleton
```java
public class MyApplication extends Application {

    public static int initNetWork;
    public static boolean LOOKING_FOR_PERMISSION = false;

    @Override
    public void onCreate() {
        super.onCreate();
        SharedPreferenceHelper.initSharedPreferenceHelper(this);
        UiUtil.initLogos();

        FirebaseOptions options = new FirebaseOptions.Builder()
                .setApplicationId("1:388503048082:android:1f0ecfca2c24532a")
                .setApiKey("AIzaSyBAYBLw5xWyJU_uSOIFHayRSpBduDw-2D0")
                .setDatabaseUrl("https://firedemo-49b5d.firebaseio.com/")
                .build();
        FirebaseApp.initializeApp(this, options, "Mypoolin <MERCHNAT-NAME>);
    }
}
```

***

### Requirements
**SUPPORTED ANDROID API LEVEL**
+ MinSDK = 17
+ Targeted = 26

### Known Issues
+ Experiencing issues while using AAPT2 at build with Studio 3.+
> If you are using the new gradle version/studio i.e. v4.1+ / 3.0.0 
> Issue can be resolved by setting the by setting `android.enableAapt2=false` in your `gradle.properties` file and restarting the Gradle daemon by running `./gradlew --stop` from the command line.

For more info refer: 
[About Android Plugin for Gradle 3.0.0](https://developer.android.com/studio/build/gradle-plugin-3-0-0.html)

