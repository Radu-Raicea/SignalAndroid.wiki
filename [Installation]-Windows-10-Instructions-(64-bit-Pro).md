"Android Studio" - https://dl.google.com/dl/android/studio/install/3.0.1.0/android-studio-ide-171.4443003-windows.exe

Once Android Studio is installed, verify that the below tools are installed, by opening Android Studio, go to:

Tools -> Android -> SDK Manager

"Android SDK manager"

"Android Support Repository" - this need to be installed via the Android SDK manager

"Java Development Kit (JDK)" compiler for example openjdk-devel - JRE alone is not enough. At least version 7 of Java is required.

JDK8: javascript: http://download.oracle.com/otn-pub/java/jdk/8u161-b12/2f38c3b165be4555a1fa6e98c45e0808/jdk-8u161-windows-x64.exe
JDK9 : http://download.oracle.com/otn-pub/java/jdk/9.0.4+11/c2514751926b4512b076cc82f959763f/jdk-9.0.4_windows-x64_bin.exe
"Git" - https://git-scm.com/download/win

* Install Chocolatey: Open cmd and paste : 

@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

"Gradle" - $ choco install gradle
