SameAs Lite Deployer's Guide
This page describes how to deploy sameAs Lite and configure it to expose linked data stores. You should be familiar with 
sameAs Lite [concepts](./Concepts.md).
---
## Operating systems
The instructions have been written with reference to three 64-bit operating systems:
* [Ubuntu](http://www.ubuntu.com/) 14.04.1.
* [Scientific Linux](https://www.scientificlinux.org/) 7.0 (Nitrogen).
* [Fedora](https://getfedora.org/) workstation 21. 
Other operating systems, or versions of these, may differ in how packages are installed, the versions of these packages 
available from package managers etc. Consult the relevant documentation for your operating system and the products concerned.
These assume you have sudo access to install and configure access and that you have created a root shell using:
    $ sudo su -
---
## Install Apache 2
[Apache 2](http://httpd.apache.org/) is a popular web server.
**Note:** These instructions assume the use of Apache 2.4 web server. Other versions of Apache 2, particularly Apache 2.2, 
differ in how they are installed, configured and managed. Consult the relevant documentation for your version of Apache 2.
### Ubuntu 14.04
Install:
    $ apt-get install apache2
