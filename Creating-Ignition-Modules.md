# Holy Crap Batman

## Things you need
- An understanding of either Java or Kotlin. Or Both. And then also Python.
- A Maven or Gradle compatible IDE (JetBrains Intellij is Recommended).
- A Strong understanding of Inductive Automation's Ignition Platform.
- JDK 11. That's probably the most important one, since oracle is up to 20. Make sure you get the right one. [JDK 17](https://forum.inductiveautomation.com/t/upcoming-java-17-migration-for-ignition-8-1/76261) is coming soon though.

To start, [TheWebPleb has a decent video](https://www.youtube.com/watch?v=RrSse5XBTDo) explaining how to load your first custom ignition module into the gateway. It covers pretty much everything I know right now, and I'll have the same steps detailed below. Go watch his video because I'm not trying to steal his thunder, and it's nice to see someone as lost as the rest of us.

Walking through TheWebPleb's steps:
- Download [Git](https://git-scm.com/downloads)
    - If you're running Ubuntu a `sudo apt install git` will get you the same thing.
- Create a folder on your computer for the git to live in.
- Right Click in the new folder once Git's installed and click open git bash here
    - Ubuntu: Open terminal here
- Type `git clone https://github.com/inductiveautomation/ignition-sdk-examples.git`
- Download [IntelliJ](https://www.jetbrains.com/idea/download/?section=linux) Community Edition, unless you want to pay for it. Then that's on you bud.
    - Available in the Ubuntu App Store
- Accept the defaults and install.
- Download and Install [JDK 11](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html)
    - Windows, update your [Environment PATH](https://www.java.com/en/download/help/path.html) variable for this and reboot.
    - Ubuntu, we're quickly approaching the point I gave up on Ubuntu due to my lack of understanding. Good Luck!
- In the IntelliJ IDE Navigate to your Git directory and if you're still following along with TheWebPleb open the perspective-component project.
- Trust the Project (if you want to continue.)
    - There's a part in here that he says took a long time, didn't take too long for me (1 minute-ish). Results may vary.
- Open the IntelliJ terminal and run one of the following
    - On Windows `./gradlew.bat buildModule`
    - On Ubuntu `./gradlew.sh buildModule`
        - Never worked for me
- Unlike his results, it WILL fail. Or it will say it did, but it's just because of the license. Open perspective-component/build and you'll see `RadComponents-unsigned.modl` anyway. It's fine.
- Open ignition.conf in the editor of your choice, on windows this file is in C:\Program Files\Inductive Automation\Ignition\data\ignition.conf.
- Add wrapper.java.additional.7=-Dignition.allowunsignedmodules=true
   - The integer doesn't matter according to ignition.
- Restart your gateway
    - open terminal and run `C:\Program Files\Inductive Automation\Ignition\gwcmd.bat -r`
- Add your modl to your gateway.

This module doesn't add any scripting, just a few new perspective components under the rad components heading.

# Things I need to Figure out
 cougheverythingcough

I'm interested in the scripting aspects of module files.

When the practice scripting module compiles it is referenced with `system.example.[javaFunctionName]`

Those are added to the component hook files and are modifiable (.example. could be .murderhornet. for example)
- need to confirm if that would still work because of the next part

The class files for that are _deep_ in the folder structure, and nothing seems to reference it.

