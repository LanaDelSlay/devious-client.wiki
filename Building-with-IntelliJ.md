<!-- omit in toc -->
# Table of Contents

- [Getting Started](#cloning-and-configuring)
  - [Cloning project and Configuring IntelliJ](#cloning-and-configuring)
  - [Building the project](#building-the-client)
  - [Running the project](#running-the-client)

# Installing and configuring IntelliJ Building and Running

## Cloning and configuring

* First install IntelliJ, once installed you'll be faced with a screen like this, click "Get from VCS".

![wiki-build-1](https://i.imgur.com/7S8jbpT.png)
* Now make paste https://github.com/jbx5/devious-client.git into the url.

![wiki-build-2](https://i.imgur.com/8Qb32R6.png)
* Click trust project.

![wiki-build-3](https://i.imgur.com/Qkgi0J1.png)
* Open the file menu by clicking the lines in the top left as shown below, ignoring any errors as we'll be fixing those soon.

![wiki-build-4](https://i.imgur.com/eLiFBt0.png)
* Click project structure.

![wiki-build-5](https://i.imgur.com/Z8badie.png)
* We need to select a JDK of version 11, to install one click the SDK box > Add SDK > Download JDK...

![wiki-build-6](https://i.imgur.com/a81Xid7.png)
* Select JDK version 11 in the top box, and in the vendor box select Eclipse Temurin (AdoptOpenJDK HotSpot)

![wiki-build-7](https://i.imgur.com/6R3rBMw.png)

* Now select temurin-11 in the SDK box as shown below and click Apply then OK.

![wiki-build-8](https://i.imgur.com/nGr7gd5.png)
* Open the file menu by clicking the lines in the top left again and going to Settings.

![wiki-build-9](https://i.imgur.com/bSmTMa1.png)
* Click "Build, Execution, Deployment" > Build Tools> Gradle and change Gradle JCM to temurin-11 click Apply then click Plugins.

![wiki-build-10](https://i.imgur.com/J6bgHcI.png)
* Search for and install Lombok then click Apply then Ok.


![wiki-build-11](https://i.imgur.com/zVkEkYf.png)

## Building The Client

* Refresh Gradle now we have IntelliJ configured.

![wiki-build-12](https://i.imgur.com/usmKod5.png)
* Wait 'til you see "BUILD SUCCESSFUL"


![wiki-build-13](https://i.imgur.com/hPo1qp6.png)
* On the left side under Project we want to expand and open devious-client > buildSrc > main > kotlin > Dependencies.kt

* Change STABLE in the unethicalliteVersion variable to "EXPIREMENTAL" as show below.

![wiki-build-14](https://i.imgur.com/4fWUcJi.png)
* On the right hand side click on the elephant and expand unethicalite > Tasks > build and then right click on build and click "Modify Run Configuration" 

![wiki-build-15](https://i.imgur.com/CXAW44y.png)
* Change the Run config from build to "build publishToMavenLocal :runelite-client:publishToMavenLocal :runescape-api:publishToMavenLocal :runelite-api:publishToMavenLocal :http-api:publishToMavenLocal -x test -x checkstyleMain"
* Then click Apply and Ok

![wiki-build-16](https://i.imgur.com/8c7fJdw.png)
* Right click the same build task and select Run as shown below

![wiki-build-17](https://i.imgur.com/GjLTILp.png)
* Wait til you see "BUILD SUCCESSFUL"

![wiki-build-19](https://i.imgur.com/nJj1QcV.png)

## Running the Client

* Navigate to and right click on Unethicalite in runelite-client > src > main > java > net > unethicalite > client 
* Click on Run 'Unethicalite.man()'
![wiki-build-18](https://i.imgur.com/6YOuVVs.png)

