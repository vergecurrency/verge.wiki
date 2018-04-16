**This is for the "QT Wallets" only:**  
[https://github.com/vergecurrency/VERGE/releases/](https://github.com/vergecurrency/VERGE/releases/)  
Please refer to the Electrum FAQ & Common Issues pages (Tor or Clearnet) for problems with Electrum

## Index:  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#how-do-i-upgrade)  
[Syncing stuck / taking forever](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#syncing-is-slow--stuck--will-take-forever)  
[Funds aren't showing in wallet](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#funds-arent-showing)  
[QT Wallet not opening at all](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#qt-wallet-wont-open)  




***

# How do I upgrade?  

[Verge QT Releases Page](https://github.com/vergecurrency/VERGE/releases)  
If you want to go straight to the latest release:  
[Verge QT Latest Release Page](https://github.com/vergecurrency/VERGE/releases/latest)

There are 2 main directories of the QT Wallet

1.  The "install directory"  
The directory where you put verge-qt.exe and verged.exe.  Can be anywhere you want on your hard drive!  I recommend unzipping the files into a new folder and name it after the version.  
Example:  
C:\CryptoWallets\Verge401  
Then when the next version comes out .. make a new one and unzip the files there:  
C:\CryptoWallets\Verge402  

2.  The "data directory"  
The default data directory on Windows is located at:  
C:\Users\xxYOUxx\AppData\Roaming\Verge  
*It's a good idea to make a shortcut to this path inside your QT folder

I explained that first because it's key to understanding how simple the QT wallet actually is.  You can "install" (unzip) the QT Wallet .exe files anywhere to any "install directory" your heart desires.  They will always reference the same "data directory".  The "data directory" is where the "meat" of the application is.  This is where your wallet.dat is, your peers.dat, and the blockchain.  

So upgrading is as simple as unzipping the new files, and running it.  Your new verge-qt.exe will reference the same "data directory" as your old one and keep chugging.  

***


# Syncing is slow / stuck / will take forever  
  
Are you on the latest release of the wallet?  
[Latest Release Page](https://github.com/vergecurrency/VERGE/releases/latest)  
You can check your current version by going to Help -> Debug in your current QT wallet:  

![](http://www.understudied.com/vergeqtpics/8_helpdebugconsole.png)  

Keep an eye on the "Connections" and "Last Block Time" on that screenshot.  If you have 0 connections, you aren't really connected and syncing.  If your "last block time" isn't todays date/time, you aren't fully sync'd.  

If you aren't on the latest:  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-&-Common-Issues#how-do-i-upgrade)  

If you are, try downloading and unzipping the latest bootstrap zip file from:  
[https://verge-blockchain.com/](https://verge-blockchain.com/)  

Follow the instructions at:  
[https://verge-blockchain.com/howto](https://verge-blockchain.com/howto)  


***


# Funds aren't showing  
There could be a few reasons why , so let's start with:
1.  Are you on the latest release of the wallet?  
[Latest Release Page](https://github.com/vergecurrency/VERGE/releases/latest)  
You can check your current version by going to Help -> Debug in your current QT wallet  

![](http://www.understudied.com/vergeqtpics/8_helpdebugconsole.png)  

If you aren't on the latest:  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-&-Common-Issues#how-do-i-upgrade)  

2.  If you are on the latest -  while you are on that Debug screen, check and make sure you are fully sync'd:  
a.  Do you have "connections" ?  
b.  Is the "Last Block Time" about the current day/time ?  

If the answer to both of those is "no", you are likely having Tor connection problems.  Are you in a country that blocks Tor?  Does your firewall block Tor?  Do you have Tor running elsewhere?

3.  Do you have the right wallet.dat file in the right data directory?  
Windows Data Directory where your wallet.dat should be: C:\Users\xxYOUxx\AppData\Roaming\Verge  
Mac Data Directory where your wallet.dat should be: ~/Library/Application Support/VERGE  
a.  Do you see your address in receiving addresses?  
b.  If you go to help -> debug -> console , and type _**listaddressgroupings**_ and/or _**listaccounts**_, do you see your address?  

4.  Do the funds show on the blockchain?  
[Verge BlockChain Explorer](https://www.verge-blockchain.info)  
search for your address.  Do you see the funds?  Do you see the transaction?  If you don't -- check with the source of the funds (Exchange, friend, wherever the coins are coming from).  At this point if it's not on the Verge BlockChain, it's not going to show up. 

5.  If 1-4 are good, then go to help -> debug -> console , and type _**scanforalltxns**_  
This process will take about 10-20 minutes to complete.

6.  Running Verge-QT with the -rescan option  
a.  Browse over to where the verge-qt.exe is  
b.  Right click on Verge-qt.exe and go to "Create Shortcut"  
c.  Right click on the new shortcut that was created and go to Properties  

![](http://www.understudied.com/vergeqthowto/ts_resync4.png)  

d.  Add -rescan at the END , after the double quotes.  put 1 space after the last double quotes.  IE:  " -rescan  

![](http://www.understudied.com/vergeqthowto/ts_resync5.png)  


Make sure you name the shortcut to something recognizable  

![](http://www.understudied.com/vergeqthowto/ts_resync6.png)  

d.  Click "OK" or Apply"  
e.  Run your new shortcut  
f.  This will take a while, so make sure you either delete the shortcut, or name it something so you don't accidentally click on it next time :)  


If you are still having issues after this, you may need to post on a forum somewhere or a chat group for further assistance.  Let them know you have tried all the steps on this Wiki!  


***


# QT Wallet won't open  

Are you on the latest release of the wallet?  
[Latest Release Page](https://github.com/vergecurrency/VERGE/releases/latest)  
You can check your current version by going to Help -> Debug in your current QT wallet:  

![](http://www.understudied.com/vergeqtpics/8_helpdebugconsole.png)  

If you aren't on the latest:  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-&-Common-Issues#how-do-i-upgrade)  

If you are on the latest:  
1.  Try temporarily disabling anti virus to see if that's the issue.  Anti Virus programs falsely label QT Wallets as "potentials".
2.  Try renaming the data directory to something else.  
a.  For Windows:  rename the Verge folder here C:\Users\xxYOUxx\AppData\Roaming\Verge to Verge_OLD , and re-launch verge-qt.  
If this works now -- close down Verge-QT.  You will need to copy your wallet.dat from Verge_OLD to the new C:\Users\xxYOUxx\AppData\Roaming\Verge  

Then you will want to download the latest bootstrap so you don't have to sync from scratch:  
[https://verge-blockchain.com/](https://verge-blockchain.com/)  

Follow the instructions at:  
[https://verge-blockchain.com/howto](https://verge-blockchain.com/howto)  