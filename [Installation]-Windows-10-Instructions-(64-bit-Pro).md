First things first, make sure you have all the prerequisites installed below:

- Android Studio :  https://dl.google.com/dl/android/studio/install/3.0.1.0/android-studio-ide-171.4443003-windows.exe

Java Development Kit (JDK) 
* JDK 8 :  http://download.oracle.com/otn-pub/java/jdk/8u161-b12/2f38c3b165be4555a1fa6e98c45e0808/jdk-8u161-windows-x64.exe
* JDK 9 : http://download.oracle.com/otn-pub/java/jdk/9.0.4+11/c2514751926b4512b076cc82f959763f/jdk-9.0.4_windows-x64_bin.exe

- Git :  https://git-scm.com/download/win

- Gradle : http://bryanlor.com/blog/gradle-tutorial-how-install-gradle-windows 

Once Android Studio is installed, verify that the below tools are installed, by opening Android Studio, go to:
```
Tools -> Android -> SDK Manager
```
Make sure to download via the SDK Manager: 

- Android SDK Build Tools (see buildToolsVersion in build.gradle)
- SDK Platform (All API levels)
- Android Support Repository
- Google Repository

## Build Instructions 
1) Clone the latest Signal repository into your workspace.

```git clone https://github.com/WhisperSystems/Signal-Android.git Signal-Android ```

2) In Android Studio, close any currently open projects. You should see the Welcome to Android Studio window.
3) Click Import Project
4) Locate the Signal project you cloned, expand it, select the build.gradle file and click OK.
5) In the following dialog, Gradle home locate the path for gradle and click OK.
6) Configure a virtual device, an easy pick is the Nexus 5X. 
6) Run / Build your project 

## Build from Terminal Instructions 
Assuming your working directory is c:\work

```cd c:\work ```

```git clone https://github.com/WhisperSystems/Signal-Android.git Signal-Android ```

``` cd Signal-Android ```

Execute Gradle

``` gradlew.bat build ```

If you see "BUILD SUCCESSFUL" then fetch and install your apk

``` c:\work\Signal-Android\build\outputs\apk\Signal-website-debug-*.apk ```

Cleaning up

``` gradlew.bat clean ```