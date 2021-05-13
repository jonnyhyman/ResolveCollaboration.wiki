# Resolve Mission Control Server - Guide

### Outline
1. Getting started

    - Server configuration
    - Tunnel configuration
    - Port forwarding
    - Creating a remote user
    - Authenticating a remote user
    - Creating, connecting, and dropping a database
    - _Set up database backups (in development)_

2. Authentication backend details

    - How authentication works
    - Possible vulnerabilities
        - DDoS
        - Packet sniffing and man-in-the-middle attacks

![](https://raw.githubusercontent.com/jonnyhyman/ResolveCollaboration/main/images/Screen%20Shot%202021-05-09%20at%206.40.03%20PM.png)

## Getting started

###    Installation
- Clone this repo's source code:
    - Option 1) `git clone https://github.com/jonnyhyman/ResolveCollaboration.git`
    - Option 2) [Download and unzip this](https://github.com/jonnyhyman/ResolveCollaboration/archive/refs/heads/main.zip)
    - Open a shell (Powershell/Terminal) and change directory to the `rmc` folder `cd /path/to/ResolveCollaboration/rmc`

- __Server on macOS__
    - Install [Homebrew](https://brew.sh/)
    - Run in Terminal:
        - `brew install wireguard-tools`
        - `brew install python3` (if you don't already have Python 3)
        - `pip install PyQt5==5.15.2 cryptography psycopg2-binary elevate`
        - `sudo python rmc_server.py`

- __Server on Windows__    
    - Install [Python 3.9](https://www.python.org/downloads/)
    - Install [Wireguard for Windows](https://www.wireguard.com/install/)
    - Run in Powershell/Command Prompt:
        - `pip install PyQt5==5.15.2 cryptography psycopg2-binary pywin32 elevate`
        - `python rmc_server.py` 

###    Server configuration

On launching `rmc_server.py` you'll be greeted by this UI.
![](configserver)

Click __"Configure Server"__
![](configserver1)

- __Server password:__ 
    - This password will be prompted for every remote user upon kakig an authentication request
    - Passwords are not stored and thus can't be given back (there is no "Forgot My Password" feature)
    - It will be turned into a non-reversible sequence of seemingly random letters, a hash.
    - For security reasons, resetting the password entails deleting the entire server configuration (all users, Wireguard configuration, etc...), so make sure you type it right the first time!
- __Server TCP port:__ 
    - This TCP port is where all authentication communication will pass through
    - This is the TCP port you will open for port forwarding later
- __Wireguard subnet:__ 
    - Choose a subnet for the VPN Tunnel which is not currently in use by your system.
        - If your local network ip looks like `10.0.0.X`, __don't__ use `10.0.0.0/24`, use something like `8.0.0.0/24`!
    - A calculator [like this one](http://jodies.de/ipcalc?host=9.0.0.0&mask1=24&mask2=) can help you understand the subnet notation of `V.W.X.Y/Z`

###    Tunnel configuration


###    Port forwarding


###    Creating a remote user


###    Authenticating a remote user


###    Creating, connecting, and dropping a database


###    Set up database backups (in development)
This feature doesn't exist yet. Check [this issue](https://github.com/jonnyhyman/ResolveCollaboration/issues/9) for updates!

## Authentication backend details

###    How authentication works
###    Possible vulnerabilities
- DDoS
- Packet sniffing and man-in-the-middle attacks