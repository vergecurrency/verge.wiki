**This is for the "QT Wallets" only:**  
[https://github.com/vergecurrency/VERGE/releases/](https://github.com/vergecurrency/VERGE/releases/)  
Please refer to the Electrum FAQ & Common Issues pages (Tor or Clearnet) for problems with Electrum

## Index:  
[Wallet takes over an hour to open](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-&-Common-Issues#wallet-takes-over-an-hour-to-open)  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#how-do-i-upgrade)  
[Syncing stuck / taking forever](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#syncing-is-slow--stuck--will-take-forever)  
[Funds aren't showing in wallet](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#funds-arent-showing)  
[QT Wallet not opening at all](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#qt-wallet-wont-open)  
[How do I import a private key?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#import-private-key)  
[Use Tor Bridges for Country/ISP Blocking Tor](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-%26-Common-Issues#tor-blocked-by-countryisp)  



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
The default data directory on **Windows** is located at:  
C:\Users\xxYOUxx\AppData\Roaming\Verge  
The default data directory on **Mac** is located at:  
Library/Application Support/VERGE  

*It's a good idea to make a shortcut to this path to get to it easier in the future.    

I explained that first because it's key to understanding how simple the QT wallet actually is.  You can "install" (unzip) the QT Wallet .exe files anywhere to any "install directory" your heart desires.  They will always reference the same "data directory".  The "data directory" is where the "meat" of the application is.  This is where your wallet.dat is, your peers.dat, and the blockchain.  

So upgrading is as simple as unzipping the new files, and running it.  Your new verge-qt.exe will reference the same "data directory" as your old one and keep chugging.  

***

# Wallet takes over an hour to open

At this time, we are fully aware of the problem with the QT wallet taking over an hour to open each time.  Unfortunately, there is no currently workaround and no fix.  

However, we are currently working on a new codebase, which will come with a brand new updated QT wallet, and the problem will be resolved.  Please bear with us, good things are coming, including:  
* a brand new Electron wallet - https://github.com/vergecurrency/vWallet  
* iPhone App  

Consider using our Electrum Tor wallet if you find the QT wallet too unusable.  Here is a link to the instructions:  
https://github.com/vergecurrency/VERGE/wiki/Electrum-XVG-Tor-Beginner's-Guide  

***

# Syncing is slow / stuck / will take forever  
  
Are you on the latest release of the wallet?  
[Latest Release Page](https://github.com/vergecurrency/VERGE/releases/latest)  
You can check your current version by going to Help -> Debug in your current QT wallet:  

![](http://www.understudied.com/vergeqtpics/8_helpdebugconsole.png)  

Keep an eye on the "Connections" and "Last Block Time" on that screenshot.  

If you have 0 connections, you aren't really connected and syncing.  Keep in mind that Tor is built-in to the QT Wallets.  It's possible your country or ISP is blocking Tor.  If you live in a country that blocks Tor, your option is to use bridges.  

If your "last block time" isn't today's date/time, you aren't fully sync'd!  

If you aren't on the latest:  
[How do I upgrade?](https://github.com/vergecurrency/VERGE/wiki/Verge-QT-Wallet-FAQ-&-Common-Issues#how-do-i-upgrade)  

If you are, try downloading and unzipping the latest bootstrap zip file from:  
[https://verge-blockchain.com/](https://verge-blockchain.com/)  

### Quick Easy Bootstrap Install Instructions:  
**Windows**  
_**extract the contents**_ of zip file to c:\users\YOU\AppData\Roaming\VERGE.  Overwrite/replace all files/folders it asks.  Don't just copy the zip file to the directory.  You need to extract the contents and replace what you have currently on your hard drive.  _**If you never got a "message" asking you if you wanted to replace/overwrite files/folders, you did it wrong, please re-read instructions.**_  

**Mac**  
_**extract the contents**_ of zip file to Library/Application Support/VERGE (SHIFT – COMMAND – L at once).  Overwrite/replace all files/folders it asks.  Don't just copy the zip file to the directory.  You need to extract the contents and replace what you have currently on your hard drive.  _**If you never got a "message" asking you if you wanted to replace/overwrite files/folders, you did it wrong, please re-read instructions.**_  

(Open Finder and navigate to your Library Folder. This map is a hidden map so you must press the commend SHIFT – COMMAND – L at once at your keyboard to open the Library folder.)  

Full bootstrap install guides:  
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
search for your address.  Do you see the funds?  Do you see the transaction?  If you don't -- check with the source of the funds (Exchange, friend, wherever the coins are coming from).  (Stealth aside)  If you can't find the transaction on the Verge BlockChain, the transaction didn't even really happen yet.  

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


***

# Import Private Key  

1)  Make sure you are fully sync'd.  See steps above for "how to sync faster" if you are having trouble with that.  
2)  Go to Help -> Debug -> Console  
3)  If your wallet is encrypted -- you will need to unlock it -- IN THE CONSOLE  
a)  type _**walletlock**_ just to check it's locked  
b)  type _**walletpassphrase 'your pass phrase in between single quotes' 600**_  
your wallet is now unlocked for 600 seconds  
4)  Type:  
importprivkey _**XXYYZZ**_  importA  
(where _**XXYYZZ**_ is your private key, and importA is a label you want to call it.  You can label it importA and change it later, so make something up, just not your private key)  
5)  The process can take anywhere from 10-30 minutes to finish, maybe longer.  Just be patient and let it complete or your wallet may become corrupt (not a big deal, can always create a new wallet).  

![](http://www.understudied.com/vergeqthowto/ts_importprivkey1.png)  

### Tips and Tricks with Importing Private Key:  
The address will show up in your "Receiving Addresses" now.  However -- if you had an address in there with the same label ((no label) is a label), it may be stuck in a sort of limbo.  
To get around it -- 2 options:  
Option A)  Give labels to things that have (no label).  
Go back to debug -> console, and run the same importprivkey command you ran on step 4 above.  You will get an error, but if you go back to receiving addresses, you will see the address imported.

Option B)  Go back to debug -> console, and run the same importprivkey command you ran on step 4 above, but change the label to something else.  You will get an error, but if you go back to receiving addresses, you will see the address imported.  


***

# Tor blocked by Country/ISP  

### If your country or ISP blocks Tor, please understand that these steps will teach you how to 'get around' the firewalls.  These steps will allow your QT client to function using the Tor network, which ultimately means you will be breaking some rules.  

Step 1) close down verge-qt if running  
Step 2) Create a file called torrc and put it in C:\Users\YOU\AppData\Roaming\VERGE\Tor.  For Mac, the directory to use ~/Library/Application Support/VERGE/Tor/  
Step 3) Find bridges to use, I used https://bridges.torproject.org/options , it will give you 3 like this:  

`95.105.66.10:9001 906A80FFA1558653CCDD18EF2B2B4B4FB2FC12C8`  
`46.50.174.182:555 7EA650C7CD20527DBC5BA39E0EFECB9CC6FB561C`  
`104.131.154.63:8443 B4AB17DADC1867D61F598658554A4DBEDFCD1548`    

Step 4) edit torrc in notepad or something similar and put in the 3 lines from step 3. Add the words "Bridge" and "obfs4" just like below, and don't forget UseBridges 1.  Your torrc should be 4 lines and look like this:  

`Bridge obfs4 95.105.66.10:9001 906A80FFA1558653CCDD18EF2B2B4B4FB2FC12C8`  
`Bridge obfs4 46.50.174.182:555 7EA650C7CD20527DBC5BA39E0EFECB9CC6FB561C`  
`Bridge obfs4 104.131.154.63:8443 B4AB17DADC1867D61F598658554A4DBEDFCD1548`  
`UseBridges 1`   

Step 5) Run Verge-QT  