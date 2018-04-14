
**This is for the "clearnet" "non-tor" electrum only:**  
[https://github.com/vergecurrency/electrum-xvg/releases](https://github.com/vergecurrency/electrum-xvg/releases)  
Check the Electrum Tor FAQs & Common Issues page for assistance with the Electrum Tor Wallet:  
[https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-&-Common-Issues](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-FAQ-&-Common-Issues)

## Index:   
[No Connections / Not Connected](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-%26-Common-Issues#no-connections--not-connected)  
[Stuck Broadcasting a Transaction](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-%26-Common-Issues#stuck-broadcasting-a-transaction)  
[TX Rejected](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-%26-Common-Issues#tx-rejected)  
[Seed restore not working](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-%26-Common-Issues#seed-restore-not-working)


***


# No Connections / Not Connected

First off, make sure you have the latest servers in your Tools -> Network:

![](http://www.understudied.com/vergeelectrumpics/7_network.png)

You should be seeing at least these 3 servers:  
1.  e1.verge-electrum.com
2.  e2.verge-electrum.com
3.  e3.verge-electrum.com

If you don't have them, please follow these steps to update your network.py file:

1.  Close down Electrum-XVG
2.  Go to https://github.com/vergecurrency/electrum-xvg/blob/master/lib/network.py
3.  Right click on "Raw" and click "Save Link As".  Save to downloads for now, or read steps 4-5-6 to save directly.

![](http://www.understudied.com/vergeelectrumpics/1a_networkpy.png)

![](http://www.understudied.com/vergeelectrumpics/1b_networkpy.png)

4.  Explore your drive to where you have Electrum-XVG files installed.
5.  Go into the _**lib**_ folder
6.  Replace the existing network.py with the network.py you downloaded.  Either save directly from step 3 or copy from downloads folder

![](http://www.understudied.com/vergeelectrumpics/1c_networkpy_replace.png)

7.  Open electrum XVG

8.  Verify the networks show up
![](http://www.understudied.com/vergeelectrumpics/7_network.png)

The Electrum servers can get overloaded at certain peak times.

You can tinker around with selecting one of the e1,e2,e3 servers and checking the "auto connect" box to see which one is behaving nicely at that time.

# Stuck Broadcasting a transaction
You probably aren't connected, see steps under "No Connections / Not Connected":
[No Connections](https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-FAQ-%26-Common-Issues#no-connections--not-connected)

# TX Rejected
Your fee isn't high enough.  Increase the fee in increments of 1 until it goes through.  The fee is calculated loosely by the number of transactions incoming to your wallet.  

Example:  
If you made 1 "deposit" of 1,000 XVG, your fee will probably be 1 XVG.  
If you made 1,000 "deposits" of 1 XVG, your fee will need to be a lot higher.

# Seed restore not working
Unfortunately if you forgot your seed, you are most likely out of luck.  There is literally nothing anyone can do "the servers" to help recover your coins.  Your seed is not stored in a "database" somewhere.

Seeds are 8 or 9 words.  Not to be confused with your "passphrase", which could be any number of words / characters / etc.  

That being said, one thing you can check is the "word list" that is used.  You need to verify all 8 or 9 words you are trying to type in actually exist.  It's possible you wrote it down wrong:
https://github.com/vergecurrency/electrum-xvg-tor/blob/master/lib/wordlist/
https://github.com/vergecurrency/electrum-xvg/blob/master/lib/wordlist/

Other things to try:  
1.  If you exported your private keys, you can import your private keys into your wallet.  
2.  If you happened to back up the Appdata\Roaming\Electrum-XVG-Tor\Wallet directory on your hard drive, you try could restoring that.  