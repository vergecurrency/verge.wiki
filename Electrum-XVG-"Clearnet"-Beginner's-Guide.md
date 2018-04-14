# Downloading:

## Required:
### 1) Electrum-XVG Wallet
https://github.com/vergecurrency/electrum-xvg/releases

The file for windows will be labeled as such.  You don't need the sourcecode.zip.  In this example, you only need the 32 or 64 bit zip.

![](http://www.understudied.com/vergeelectrumpics/0_download.png)



### 2) Updated lib\network.py file:

https://github.com/vergecurrency/electrum-xvg/blob/master/lib/network.py

Right click on "Raw" and click "Save Link As"

![](http://www.understudied.com/vergeelectrumpics/1a_networkpy.png)

![](http://www.understudied.com/vergeelectrumpics/1b_networkpy.png)

Just save this file to your downloads folder for now, we will come back to it real soon.

## Optional:
  None
  
# Installing:
Electrum-XVG for Windows isn't really an install as much as it is an "unzip".  Simply create a directory anywhere on your hard drive, and unzip. 

In the first section we downloaded the network.py file.  Go to where you just unzipped Electrum-XVG, go into the lib folder, and replace the existing network.py with the network.py we downloaded. 

![](http://www.understudied.com/vergeelectrumpics/1c_networkpy_replace.png)

# Running:
Run electrum-xvg.exe.

# New Wallet:

![](http://www.understudied.com/vergeelectrumpics/2_newwallet.png)

# Electrum Seed
You will be given an 8 or 9 word seed.  Just like it says, it is absolutely CRITICAL that you save this to a safe place.  

![](http://www.understudied.com/vergeelectrumpics/3_seed2.png)

![](http://www.understudied.com/vergeelectrumpics/4seed2.png)

After you make your initial wallet, I would even try to create a new wallet and use the seed to restore, just to make sure it works.

# Encrypting
You should strongly consider encrypting with a pass phrase that's DIFFERENT from your SEED.  DO .. NOT .. GET .. THESE .. CONFUSED.  They are different, and you will need BOTH.

![](http://www.understudied.com/vergeelectrumpics/5_passphrase.png)


# Files/Directories of an Electrum "Clearnet" Wallet
There are 2 main directories of the Electrum "Clearnet" Wallet

   1) The directory where you unzipped the electrum-xvg files
   
      Can be anywhere you want !

   2) The "data directory"
   
   The default data directory on Windows is located at:
   
   C:\Users\xxYOUxx\AppData\Roaming\Electrum-XVG
   
   *It's a good idea to make a shortcut to this path

![](http://www.understudied.com/vergeelectrumpics/10a_appdata_electrum_plain.png)

# Your Verge Addresses
When you first create the an electrum wallet, you will get 20 new addresses.  

![](http://www.understudied.com/vergeelectrumpics/11_addresses.png)

# Backup

### By Files/Directories
-backup the "Wallet" folder under your "data directory" (default at C:\Users\xxYOUxx\AppData\Roaming\Electrum-XVG)

![](http://www.understudied.com/vergeelectrumpics/10_appdata_electrum.png)

### By seed 
-You should have written this down already in a safe place :)

### (Optional) Getting your private keys
Your private keys need to be EXTREMELY secured by you.  Anyone with access to your private key(s) will have access to your wallet, no passphrase or seed necessary!  Use with extreme caution !
	1)  Go to Wallet -> Private Keys -> Export
	
![](http://www.understudied.com/vergeelectrumpics/9a_export.png)   

![](http://www.understudied.com/vergeelectrumpics/9b_export.png)