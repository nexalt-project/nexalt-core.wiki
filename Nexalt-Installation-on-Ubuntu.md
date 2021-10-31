Nexalt installation is very simple just follow these steps to install nexalt in ubuntu 18.04 or 20.04.
1. Install dependencies first
* add-apt-repository ppa:bitcoin/bitcoin
* apt-get update
* apt-get install libdb4.8-dev libdb4.8++-dev
* apt-get install libboost-all-dev libzmq3-dev libminiupnpc-dev
* apt-get install curl git build-essential libtool autotools-dev
* apt-get install automake pkg-config bsdmainutils python3
* apt-get install software-properties-common libssl-dev libevent-dev
2. get the nexalt core script and clone it into your server. By default, it will clone into the "nexalt-core" folder if you want to change its folder then simply add the folder name end of the line
* git clone https://github.com/nexalt-project/nexalt-core.git (folder name here)
3. cd nexalt-core
4. ./autogen.sh
5. ./configure
6. run make command on screen because it will take up to 1-2 hours to make.
* screen
* make
* disconnect screen
7. when nexalt "make" is done then install it.
* make install
8. when nexalt installation is done then simply run daemon by this commond
* nexaltd -daemon
9. Now sync it with the network and start using.