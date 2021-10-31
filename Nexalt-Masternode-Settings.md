For setup, a master node required 10,000 XLT to stake in a server with a dedicated IP. if you don't have nexalt installed on server than follow this article "[Nexalt Installation](https://github.com/nexalt-project/nexalt-core/wiki/Nexalt-Installation-on-Ubuntu)"

***
1. get an address at which you store the exact 10,000 XLT. Please keep its transaction ID and output index
* getaccountaddress "Alias"

//this is an example to getaccountaddress
//getaccountaddress MY_MasterNode
//suppose you get this key X7ge7o2HbMEFLVXXNzR4AbdseU6jPYc5DV
***

***
2. Dump the above key by using this command
* dumpprivkey "KEY"

//this is an example to dumpprivkey "KEY"
//dumpprivkey X7ge7o2HbMEFLVXXNzR4AbdseU6jPYc5DV
//results: C1VBiCVLiEWDRE6Z8Q2cn1EXVvd9tbQpcxLQCcgGzi7dLzVVyWzS
***

***
3. add master node configurations in nexalt.conf file
masternode=1
masternodeaddr="IP:Port"
masternodeprivkey="Your Dumped PrivKey"

//this is an example for nexalt.conf file for masternode.
masternode=1
masternodeaddr=10.10.10.10:1234
masternodeprivkey=C1VBiCVLiEWDRE6Z8Q2cn1EXVvd9tbQpcxLQCcgGzi7dLzVVyWzS
***

***
4. add master node configurations in masternode.conf file
alias IP:Port DumpedPrivKey TransactionID output index

//this is an example for nexalt.conf file for masternode.
MY_MasterNode 10.10.10.10:1234 C1VBiCVLiEWDRE6Z8Q2cn1EXVvd9tbQpcxLQCcgGzi7dLzVVyWzS 776d5d0f7aa02f38bfbac4d2e06aa890f6d809da51333f7ab5757e0520f665c6 0
***