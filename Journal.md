# Journal

This is the journal!
In here there will be all the decisions taken during the development of the project.


## Day 1

For a while I've been thinking about how anoying it is when I what to leave my computer without stoping what I'm doing (e.g. watching a video/stream, talking on call...).

### Goal
Proof of concept and for my personal use.
I thought of creating this application along with an android app.
Where I could quickly control my audio settings:
* audio inputs devices
* audio outputs devices
* microphone gain
* microphone toogle

### Plan
The plan, for now, is to develop this application to be decentralized.
Meaning it doesn't require a main device, nor a server or an account, in contrast with spotify for instance.

### User Experience
The UX is expected to be like the following lines:
* Create a "network" in any device (generates an shows the user a "mnemonic" sequence of characters that will be used to identify the network).
* Connect to the "network" using the "mnemonic"
* Send commands from any connected device

### Concepts
In order to aid the understading some points must be made, like, for instance:
* **Stage** - previously meantioned as "network" is a concept to describe the communication on the actual lan network, which means to create the ideia that devices can on send commands to other devices that are on the same "virtual (exclusive) space".

* **Invite** - "mnemonic" is used here to describe the sequence of characters that will be used to identify the stage and to make a request from any device on the network to connect to it.

* **Stranger** - Any device that tries to join a stage.

* **Door** - Protocol that defines the way devices can join a stage.

* **Guest** - Any device that provides a valid invite at the door.

* **Doorman** - The device that is already on the stage from wich the user is fetching a invite.

* **Credential** - Invite used to encrypt all the coomunication between guests.

### The door protocol
For network communication, since the system is decentralized, there's a need to have peer-to-peer connections.
Which is tangible since all devices must be in the same network.
With this in mind the network protocol must follow this steps:
<div align="center">
    <img src="https://github.com/48276AntonioMarques/somixol/assets/80787328/1340bf08-6dba-4452-a012-32ea635bb82a" alt="Image explaining protocol"/>
</div>

### Broadcasting
For the doorman's broadcasting this article looks like the starting point: [Java broadcast/multicast](https://www.baeldung.com/java-broadcast-multicast).
The invite will have the port used on the broadcasting embebed.
