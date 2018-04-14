## Downloading:

### Required:
1) Verge-QT Wallet
https://github.com/vergecurrency/VERGE/releases

The file for windows will be labeled as such.  You don't need the sourcecode.zip.  In this example, you only need the release_windows.zip

You will never need any prior versions of the QT wallet.  Always go right for the latest.  You can even use this link to take you right to the latest:  
https://github.com/vergecurrency/VERGE/releases/latest


![](http://www.understudied.com/vergeqtpics/0_download.png)

### Optional but you really want this:
1) https://www.verge-blockchain.com/

The big zip file will be named like: 
> server1_QT-Wallet_v4.x_Verge-Blockchain_2018-April-12.zip

Go ahead and fire off a download of it since it will take a few minutes.  We'll come back to this later in the guide.

## Installing:
Verge-QT for Windows isn't really an install as much as it is an "unzip".  Simply create a directory anywhere on your hard drive, and unzip.  It's good practice to call the folder you create the version number.  
IE:  C:\cryptowallets\Verge402\

## "Upgrading":

On the flip side, there's nothing to really "uninstall" either if you have older versions.  If this is an "upgrade", just follow the install steps and create a new folder called like:  
C:\cryptowallets\Verge###\  
(where ### = version number)  
and unzip the new files to that directory.

It's perfectly acceptable to have multiple versions on your computer.  **Just don't run the older versions**. There's no real need to keep the older versions after a certain point in time, and older versions eventually stop working outright.

Just make sure you don't confuse yourself if you do this.  Make sure that no matter what versions you have on your hard drive, you are RUNNING the latest !

## Running:
Run verge-qt.exe.

The first time you run it -- it should open pretty quick:

![](http://www.understudied.com/vergeqtpics/4_blank_its_ok.png)

## Files/Directories of a QT Wallet
There are 2 main directories of the QT Wallet

   1) The directory where you put verge-qt.exe and verged.exe     
      _Can be anywhere you want !_

   2) The "data directory"     
      The default data directory on Windows is located at:     
      C:\Users\xxYOUxx\AppData\Roaming\Verge     
      _*It's a good idea to make a shortcut to this path inside your QT folder_

![](http://www.understudied.com/vergeqtpics/5_appdata_folder.png)


## Your Verge Address
When you first open the QT wallet, you will get a new address.  However, before you send coins to it, let's do a couple things.

## Encrypt , New Address, and Backup

### Encrypt
The first thing you want to do is encrypt your wallet.  You don't HAVE to, but it's extremely advised.
Go to Settings -> Encrypt Wallet

![](http://www.understudied.com/vergeqtpics/10a_encrypt.png)

Type in a pass phrase and DO .. NOT .. FORGET .. IT.  IF YOU LOSE THIS, YOU LOSE YOUR COINS.

![](http://www.understudied.com/vergeqtpics/10_encrypt.png)

After encryption, Verge will shut down.  Go ahead and open verge-qt again.

# Testing your passphrase

_**It is absolutely critical that you test your pass phrase out before you send coins to your wallet address.**_  If you send coins, and find out later that your passphrase doesn't work because you wrote it down wrong or are copying/pasting incorrect, you are going to be extremely angry.

Go to Settings -> Unlock wallet

![](http://www.understudied.com/vergeqtpics/11_unlock.png)

![](http://www.understudied.com/vergeqtpics/12_unlock_2.png)

If you unlocked it, the little lock in the bottom right should be unlocked, you can mouse over it to see

![](http://www.understudied.com/vergeqtpics/13_unlocked.png)

Now lock it

![](http://www.understudied.com/vergeqtpics/14_lockit.png)

If you are good, skip to the next section.  If you want to double check your passphrase is good (you should want to), go to Help -> Debug -> Console
type:  
walletpassphrase 'YOUR PASS PHRASE HERE BETWEEN SINGLE QUOTES' 600

make sure you use single quotes.  The 600 means your wallet will be unlocked for 600 seconds.

If you type it in wrong, it will tell you.  If you type it in right, you will just get an empty line, and you can also see that your wallet is unlocked in the gui again.

![](http://www.understudied.com/vergeqtpics/15_walletpassphrase.png)

### New Address
Create a new address, give it a label.  For security reasons, it's a good idea to NOT use the first address.  You can't delete it, but that's ok.  Just don't send coins to it.  If you already did, don't panic.  You are still safe.  Just make sure you didn't back up any wallet.dat files yet, and delete them if you have.

![](http://www.understudied.com/vergeqtpics/16_create_new_address.png)

It's extremely good practice to send a few coins first to the address and make sure you receive them.  Don't send thousands of coins.  

And before you EVER send coins, make sure you:
   1) Have a backup of your wallet
   2) Can unlock it with your passphrase

### Backup
Now we are ready to BACK UP THE WALLET.  Don't be that person who thinks their computer hard drive will never crash.  Here's a tip:  **IT WILL**

It's good practice to backup the file and give it a date in the filename.  This is so you can have multiple backups.

E V E R Y time you make a transaction, you need to back up your wallet.dat file and give it a new date in the filename (ie wallet_XVG_2018_04_14.dat).  Sometimes sending coins will create "Change Addresses" that you won't be aware of unless you are REALLY paying attention.  Take frequent backups, save them to 2 different jump drives, and definitely make backups after EVERY transaction !!!

![](http://www.understudied.com/vergeqtpics/17_backup.png)

![](http://www.understudied.com/vergeqtpics/18_backup2.png)

![](http://www.understudied.com/vergeqtpics/19_backedup.png)



# (Optional) Getting your private key
	1)  Get your verge public addres you generated above
	2)  Go back to Help -> Debug -> Console
	3)  Type walletlock
	4)  Type walletpassphrase 'YOUR PASS PHRASE' 600
	5)  Type dumpprivkey YOUR_PUBLIC_ADDRESS_FROM_STEP_1

![](http://www.understudied.com/vergeqtpics/20_dumpprivkey.png)
	



## Syncing

Back up top in the download section, I said that downloading the "bootstrap" was optional.  This is where it comes in.

You have 2 options:  
1. Sync from scratch -- nothing wrong with this.  It may take a couple days.

![](http://www.understudied.com/vergeqtpics/6_syncingfromscratch.png)

2. Download the bootstrap from https://www.verge-blockchain.com/

After download, close down Verge-QT, go back to the "Data Directory" (C:\Users\YOU\AppData\Roaming\Verge) and unzip the bootstrap there, replacing all existing files

![](http://www.understudied.com/vergeqtpics/21_bootstrap.png)

![](http://www.understudied.com/vergeqtpics/21_bootstrap_replace.png)

Now open up Verge-QT.  It may take a bit to open up.  "Loading Block Index" can take up to an hour your first run.

After the wallet loads, you should be very close to full sync, but might need another couple hours.

After about 10 minutes, you can check Help -> Debug .  Make sure you have Connections and your "Last Block Time" is getting closer to today's date/time.

Pro Tip:  If you ever have issues with the Verge-QT wallet and are posting an issue on a forum, it's always AWESOME if you can include a screenshot of your Help -> Debug -> Information tab.  Us troubleshooters can tell a LOT from just this screenshot:

![](http://www.understudied.com/vergeqtpics/8_helpdebugconsole.png)