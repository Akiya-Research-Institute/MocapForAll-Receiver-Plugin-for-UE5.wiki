# Table of contents
It is basically the same as [the UE4 version](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE4/wiki/How-to-use). Only the differences are described here.

- Download and setup
  - Download
  - Setup
- Example1: Receive transforms
  - Settings in Receiver plugin
    - Show plugin contents and open sample map
    - [Settings](#Settings)
  - Settings in MocapForAll
  - Run
- Example2: Animate MetaHuman
  - [Settings in MocapForAll](#Settings-in-MocapForAll)
  - Import MetaHuman
  - Setup BP for MetaHuman
  - Record animation of MetaHuman by Take Recorder
  - Replay animation of MetaHuman by Sequencer
- Example3: Animate VRM
  - Settings in MocapForAll
  - Install VRM4U
  - Setup BP for VRM
  - Record animation of VRM by Take Recorder
  - Replay animation of VRM by Sequencer

# Settings
Select "World Outliner > BP_Sample1_TransformCubes" and select "Details > OscReceiverComponent (Inherited)". Then edit the following variables:
- ~~OSC Server IP Address: If MocapForAll is running on the same PC, 127.0.0.1. If MocapForAll is running on other PC, put the IP address of the PC which runs the receiver plugin.~~ (no longer needed)
- OSC Server Port: A port number which is not used by other apps.
>![image](https://user-images.githubusercontent.com/89242761/130410221-18a63e9d-1369-4b9d-894a-bf7635d85c80.png)

# Settings in MocapForAll
MocapForAll v1.9.1 or above is required.
In MocapForAll,
- **select the model of the MetaHuman which has the same sex, size and weight as the MetaHuman you want to animate.**
- turn on "Settings > Data export > VMT protocol > **Send bones**"
- turn on "Settings > General > Capture hand" if you want to capture finger movements.
- enter the IP address of the PC which runs the receiver plugin in "Settings > Data export > destination IP address for VMT and VMC". If receiver plugin runs on the same PC, enter 127.0.0.1.
- enter the same port as the receiver plugin in "Settings > Data export > VMT protocol > Send tracking points"
>![image](https://user-images.githubusercontent.com/89242761/130410665-791bc436-059c-4cbb-bc0b-517a93608feb.png)