The software team of RobOrchestra deals with writing the code that controls the performance of the orchestra using timed MIDI messages. We write music generation algorithms that generate unique polyphonic music in real time. Because many of our algorithms are probability based, you will never hear the same piece twice when running our algorithms! We currently have two different methods we use to send MIDI messages to the orchestra: Processing's MidiBus Library(recommended for windows users) and the Java Sound API(recommended for mac users). Regardless of your computers operating system, it is recommended you set up both methods.

## MidiBus Setup
* Download [Processing](https://processing.org/download/) and install it. Processing is a java-based software sketchbook that has many convenient libraries for creating audio and visual art.
* Open Processing. In the toolbar navigate to sketch>import library>add library. In the search bar type in "midi" and the library called "The MidiBus" should come up. Select the library and click install
* To test your setup, navigate to Examples/MidiBus_TestCode on the github repo and open the file MidiBus_TestCode.pde. The file should open in Processing. Press the play button to run the code. You may have to adjust the output variable to get the correct MIDI output for your computer. The indexes for your computers MIDI outputs will be listed in the console when you run the code.
* If you are running the test code on a Windows machine, you should hear sound. Mac users may not hear any sound output because OS X does not include a built in MIDI sequencer like Windows does. However, when the orchestra is plugged into a Mac laptop, the laptop will be able to send MIDI messages to the orchestra.

## Java Sound API Setup
* Download the [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) and install it. The Java JDK includes the Sound API that we will use.
* Install a Java IDE of your choice. Some commonly used ones are [NetBeans](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html), [Eclipse](https://eclipse.org/downloads/) and [IntelliJ](https://www.jetbrains.com/idea/). The IDE is just an environment where you run and edit your Java code, so you cal use any program you like.
* Download [Processing](https://processing.org/download/) and install it.
* To test you setup, navigate to Examples/Midi_Interface_Test in the Github repo, and open Midi_Interface_Test.pde. The file should open up in Processing.
* Run the code by pressing the play button. If you are not hearing sound, you may have to alter the deviceIndex variable. Once you run the code, a list of available MIDI Output devices will appear in the console along with their indexes. Alter deviceIndex to these options until you hear sound when the code runs.

## Using the MidiBus
Coming Soon...

## Using the Java Sound API
