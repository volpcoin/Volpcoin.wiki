# Pre-Requesites

* (For Debian and Ubuntu:)

```ruby
sudo apt-get install qt5-qmake libqt5-dev libqt5webkit5-dev build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl-dev libdb++-dev libminiupnpc-dev libminiupnpc8
```

# Installation instructions

* Linux

Unpack volpcoin-qt-v1.0.0.0-linux64.zip


Run Volp-qt


* Daemon

Unpack volpcoin-daemon-v1.0.0.0-linux64.zip


Create Volpcoin.conf in ~/.Volpcoin --

# Sample Volpcoin.conf
```ruby
listen=1
server=1
daemon=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcport=30450138
addnode=35.184.244.184 
addnode=104.198.191.31
addnode=104.198.228.175
```
Run on terminal ./Volpd

Your wallet is located in ~/.Volpcoin.

### Note: The Volp-qt and Volpd is only available for 64 bit .