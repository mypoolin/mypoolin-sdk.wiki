# SDK Integration Steps in Android Studio

## Download
### Gradle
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
### Maven
 > ```xml
 > <dependency>
 >     <groupId>com.mypoolin</groupId>
 >     <artifactId>sdk</artifactId>
 >     <version>2.1.2</version>
 > </dependency>
 > ```


