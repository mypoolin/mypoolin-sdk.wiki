# Introduction
This is the documentation for integrating WibmoPay payment gateway on your Android app.

## **Mypoolin SDK Integration Steps in Android Studio**
### Step 1. Download Repository
#### Gradle
Add this to your **project level** `build.gradle` file in your studio project
> ```gradle
> buildscript {
>   repositories {
>      mavenCentral()
>   }
>}
> ```

Add this to your **module level** `build.gradle` file in your studio project
> ```gradle
> compile 'com.mypoolin:sdk-pg-lite:0.0.1'
> ```
Or
#### Maven
 > ```xml
 > <dependency>
 >     <groupId>com.mypoolin</groupId>
 >     <artifactId>sdk-pg-lite</artifactId>
 >     <version>0.0.1</version>
 > </dependency>
 > ```

