**This is for the "Tor" electrum only:**  
[https://github.com/vergecurrency/electrum-xvg-tor/releases](https://github.com/vergecurrency/electrum-xvg-tor/releases)  
Check the Electrum "clearnet" FAQs & Common Issues page for assistance with the Electrum "Clearnet" Wallet:  
[Electrum Clearnet FAQ / Common Issues](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-&-Common-Issues)

## Index:  
[No Connections / Not Connected](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-%26-Common-Issues#no-connections--not-connected)  
[Stuck Broadcasting a Transaction](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-%26-Common-Issues#stuck-broadcasting-a-transaction)  
[TX Rejected](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-%26-Common-Issues#tx-rejected)  


***


# No Connections / Not Connected  
**Tor is banned in certain countries and even some ISPs.  This wallet requires the Tor browser to be running.**

1.  Make sure you have the Tor browser installed and running:  
[https://www.torproject.org/download/download](https://www.torproject.org/download/download)

2.  Make sure "Auto Connect" is UNchecked  

![](http://www.understudied.com/vergeelectrumtorpics/4_networksettings.png)  


3.  Update your network.py  
a)  Browse to: https://github.com/vergecurrency/electrum-xvg-tor/blob/master/lib/network.py  
b)  Right click on the "Raw" button towards the top right of the page, and "Save Link As"  
![](http://www.understudied.com/vergeelectrumtorpics/3_raw_save.png)  

c) Explore your drive to where you have Electrum-XVG files installed  
d) Go into the _**lib**_ folder  
e) Replace the existing network.py with the network.py you downloaded 


 

![](http://www.understudied.com/vergeelectrumtorpics/2_tor_lib.png)  


If you are still having issues -- tinker around with the Network Settings screen.  Try:  
-using/not using SSL  
-select each server individually and CHECK autoconnect  
-change the proxy

Most of all, just try to be patient!


# Stuck Broadcasting a transaction
You probably aren't connected, see steps under "No Connections / Not Connected":
[No Connections](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-%26-Common-Issues#no-connections--not-connected)

# TX Rejected
Your fee isn't high enough.  Increase the fee in increments of 1 until it goes through.  The fee is calculated loosely by the number of transactions incoming to your wallet.  

Example:  
If you made 1 "deposit" of 1,000 XVG, your fee will probably be 1 XVG.  
If you made 1,000 "deposits" of 1 XVG, your fee will need to be a lot higher.