# What is I2P Anonymous Network
The Invisible Internet Project (I2P) is a network that focuses on anonymizing users and provides secure internal connections between clients as it is a decentralized network. It allows users to create and access content on a network that is both distributed and dynamic. I2P is intended to protect communication and resist monitoring by third parties such as ISPs. I2P is accessible online, but requires dedicated software to use and access. 
# How I2P Works
I2P can only be accessed using software written in Java. In order for I2P to function, it relies on Peer-to-Peer participation which creates secure tunnels between users. These tunnels provide additional security as well as anonymity for all users on the I2P network. With every device in the network acting as a router, this creates the decentralized network. This makes monitoring difficult, or even impossible to observe where data is coming from and where it is going to. This is referred to as Garlic Routing.
# Garlic Routing
Garlic Routing involves the grouping and encrypting of multiple packets simultaneously rather than encrypting a single data packet. The result is that each packet is independent of each other and therefore does not affect the state of any other packets. These packets can travel to their destination and when they arrive, they break off which makes tracking these packets more difficult.
# Setup
The first step to set up and use I2P is to ensure Java is installed in your environment. Java is the software used to create and access the I2P network. I set my environment up with Windows and used [Java 8](https://java.com/en/download/). 

The next step is to download I2P from [https://geti2p.net/](https://geti2p.net/). I used all the default configurations. After the installation is complete you can run I2P by using the "Start I2P" entry from the Start Menu or from the Desktop.

The last step is to install a browser. It is recommended to use either Firefox or Tor Browser as both of these browsers allow for the correct proxy configurations and are less invasive with privacy than other browsers such as Chrome. 

Once the browser is installed you can either manually configure the proxy settings or you can install an I2P profile for the browser. I used the Firefox browser profile which can be found at [https://geti2p.net/en/download/firefox](https://geti2p.net/en/download/firefox).
# Configure I2P Bandwidth
Connecting to the I2P router for the first time automatically directs to the bandwidth configuration wizard. Most of these configuration setting can be left as default. The bandwidth configuration page is where you can customize how much room you want to give I2P to operate. 
# I2P Services
Some of the primary services that I2P has to offer are:
1. Email/messaging

I2P has a mail service known as I2P Bote. This service is fully decentralized and is used to distribute anonymous, encrypted mail that no one can intercept. The service is run on Susimail which is web-based and is run and hosted by Postman.

2. Eepsites

This is the name for the sites on the I2P network. These sites typically have the .i2p suffix and can only be accessed within I2P.

3. Torrents

I2P offers the capacity to torrent safely using theiur inbuilt torrent client, I2PSnark, which can be accessed from the router console.

4. IRC (Internet Relay Chart)

These are the I2P chat rooms. This requires you to have a client already installed on your system. The documentation to set this up can be found at https://i2pd.readthedocs.io/en/stable/tutorials/irc/
# Reflection
[I2P Reflection](https://github.com/dylanq2021/Systems-Security/wiki/I2P-Reflections)
# Panopto Video
[I2P Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f9c3f842-756d-4f57-8e71-ac660164c7c7) (Requires a Champlain login)
# References
https://geti2p.net/en/docs

https://geti2p.net/en/download/windows
