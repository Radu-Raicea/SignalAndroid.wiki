## Prerequisites
* "Android Studio" - https://developer.android.com/studio/index.html#mac-bundle

Once Android Studio is installed, verify that the below tools are installed, by opening Android Studio, go to:

Tools -> Android -> SDK Manager 

* "Android SDK manager" 
* "Android Support Repository" - this need to be installed via the Android SDK manager


* "Java Development Kit (JDK)" compiler for example openjdk-devel - JRE alone is not enough. At least version 7 of Java is required.
- JDK8: javascript: http://download.oracle.com/otn-pub/java/jdk/8u161-b12/2f38c3b165be4555a1fa6e98c45e0808/jdk-8u161-macosx-x64.dmg
- JDK9 : http://download.oracle.com/otn-pub/java/jdk/9.0.4+11/c2514751926b4512b076cc82f959763f/jdk-9.0.4_osx-x64_bin.dmg

* "Git" - https://git-scm.com/download/mac

* "Gradle" - Open terminal and : $ brew install gradle

# assuming your working directory is /work
cd /work
git clone https://github.com/Radu-Raicea/SignalAndroid.git Signal-Android
cd Signal-Android

# Open Android Studio 
- Open your cloned Signal repo location on your computer as an existing project
- Click the Run Project button for Signal
- Create a new Virtual Device 
- Select a Device , I suggest a Nexus 5X 
- Build the project

