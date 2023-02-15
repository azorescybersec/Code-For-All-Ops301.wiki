These are my Reading Notes!

******Add a link to this new page under the Table of Contents for this course.******
******Complete the reading assignment in your new page by adding notes as follows:******
******Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.******
******Answer each and every question or prompt presented in the assignment above.******
******If there are no questions provided, summarize and explain this topic via an analogy from your previous work or home experience.******
******Make a section in your notes titled ## Things I want to know more about, and anytime a question arises in your mind, or something catches your curiosity, note it under this heading.******
******If you utilize any content directly from the reading sources, be sure to identify what you are quoting, and cite the source.******
******To submit this assignment******
******Publish your updates.******
******Copy the rendered content, and paste it into the discussion.******


# Reading 01

[Professor Messer OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

What is the OSI Model?

* Describes the way traffic is moving from one part of a network to another part.

Layer 1 | Physical Layer

* The physics of the network
* Related to signaling, cabling, connectors (cables, fiber, the signal itself)

Layer 2 | Data Link Layer

* The foundation of communication is at this layer
* MAC Address, Switch Forwarding
* Also referred as the "switching" layer because switches make forwarding decisions based on MAC Addresses

Layer 3 | Network Layer

* Also called the "routing" layer
* Layer associated with IP Addresses. Any device (routers) making forward decisions based on these IP Addresses are communicating (packets) at this layer.
* Frames are fragmented into smaller pieces in order to be moved to different types of networks (example: ethernet to WAN to ethernet). Fragmentation occurs in this layer.

**Layer 4 | Transport Layer**

* The "Post Office" Layer because describes how data is being delivered and where is being delivered into a system.
* Protocols Used (TCP and UDP) and respective port numbers
* Example: Used when accessing a web page but The page is so large that you can't send all the data in one frame. Instead data is splitted up into several frames and send these individual pieces across the network where they are put back together on the other side.

**Layer 5 | Session Layer**

* Designed to stop and start communication between one endpoint and another. This is where we use control protocols or tunneling protocols in order to begin the communication of data between one device or another. 
* Example: one device may as in a browser "can we talk?". It's communicating that information to google which will then setup a session and begin transferring information.

**Layer 6 | Presentation Layer**

* Just before we are able to view info on our screen the presentation layer takes it and puts it into an understandable format.
* Encoding of Characters or encryption of application data (Application Encryption SSL/TLS)

**Layer 7 | Application Layer**

* Layer that humans get to see (browser), the information presented.

Example of Real World conversation:
* Application - https://mail.google.com
* Presentation - SSL Encryption (information received and sent through google is encrypted by this layer)
* Session - Link the presentation to the transport (links everything above together to be sent down)
* Transport - TCP encapsulation (to send tcp data)
* Network - IP encapsulation (IP addresses)
* Data Link: Ethernet (ethernet frames are prepared here)
* Physical: Electric signals (that permite communications)

[Professor Messer - Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)

![image](https://user-images.githubusercontent.com/125040652/219037845-bd9416b1-e624-4542-9c3a-ac1339a12ff3.png)

MTU: Maximum Transmission Unit
* Maximum IP Packet to transmit (but not fragmented)
  * Sometimes data needs to be fragmented to be sent through networks but that's not ideal because it slows things down

[Packets, Routers and Reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)




# Reading 02

# Reading 03
