We've arrived at counts for our RNASeq experiment, and we don't foresee needing to use ISAAC anymore for our data. Back ups *are not guaranteed* so we definitely want to back up our work to google drive. What would we want to back up?

* raw data
* instructions for how we processed the data (you are using an e notebook, right?!?)
* final counts

Possibly the bam files as well, which are very useful for visualizing read mapping, generating figures for papers, and asking more questions about the data. 

We can secure copy them to a laptop or office/lab computer, or since raw data is large, directly to an external hard drive connected to the computer. But hard drives fail. We can also transfer to google drive or one drive. Did you know we get [*unlimited* space on google drive](https://oit.utk.edu/instructional/strategies/toolkit/teaching-tools-course-content/google-drive/) with our UTK accounts and [5Tb of space on One Drive for Business](https://oit.utk.edu/instructional/strategies/toolkit/teaching-tools-course-content/onedrive-for-business/)? Its AWESOME, I currently have 10Tb of data on mine and its *free*.

How do we get files from ISAAC to google or one drive? Instead of transferring locally then trying to drag and drop through a web browser, there's a great utility called rclone.

## Install

Since the class is almost over, we're going to install the software in your home directory, so you'll have it. (You could also ask the ISAAC staff to intall it through the module system).

qsub to a login node.

```
curl -O https://downloads.rclone.org/rclone-current-linux-amd64.zip
unzip rclone-current-linux-amd64.zip
```

You should now have a directory called `rclone-v1.53.2-linux-amd64` and inside it, an executable called `rclone`.

Lets make sure it works:
```
./rclone-v1.53.2-linux-amd64/rclone 
```
You should see help instructions.

## Remote config
Now you have to tell rclone how to find your google drive (I'm picking that one as our example since its unlimited, but it works with [many services including OneDrive, DropBox, etc](https://rclone.org/).

```
./rclone-v1.53.2-linux-amd64/rclone config
```

The above command initiates an interactive session where you have to respond to each question it is asking. You may see something like this - 
```
No remotes found - make a new one
n) New remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
n/r/c/s/q>
```
Here, for a new remote, type `n`. Then it will ask you for the name of that remote. Use something simple, you will need this later - I used `mstaton1_gdrive`

Then it will ask you what type of storage to use at the prompt `Storage>`. For Google Drive Type `13`.
You can leave these entries blank - 
```
client_id>
client_secret>
```
Next, it asks about `scope>`. Type `1`.
Then leave the following blank - 
```
root_folder_id>
service_account_file>
```
Then you will see - 
```
Edit advanced config? (y/n)
y) Yes
n) No
y/n>
```
Make sure to type `n` there.
Then comes - 
```
Remote config
Use auto config?
 * Say Y if not sure
 * Say N if you are working on a remote or headless machine or Y didn't work
y) Yes
n) No
```
**IMPORTANT** - Type `n` here.
***
After this you will see a link. Copy and paste that link to your browser and it should provide you a verification code. Copy that verification code back to the terminal. Then, if prompted, select your UT google account. Then you would wanna come back to the terminal and you will see something like this -
```
Configure this as a team drive?
y) Yes
n) No
y/n> 
```
Type `n` here. <br/>
After this, this would come up - 
```
type = drive
scope = drive
token = {"access_token":"ya29.a....."}
--------------------
y) Yes this is OK
e) Edit this remote
d) Delete this remote
y/e/d> 
```
If you are satisfied with all the settings type `y` and there you go, you are all set! You can quit with q.


Then I type the following command to list directories in the top level of my drive - 
```
./rclone-v1.53.2-linux-amd64/rclone lsd mstaton1_gdrive:
```
**NOTE** - I typed `mstaton1_gdrive` because I named my remote `mstaton1_gdrive`. You would wanna use whatever you typed and same for the next commands.<br/>

**NOTE** - This won't work without the : at the end

**NOTE** - Use `ls` to list everything, `lsd` to list only directories

Check directories of a specific folder:

```
./rclone-v1.53.2-linux-amd64/rclone lsd mstaton1_gdrive:STATON_SERVER_BACKUPS
```

## Copy over files

Lets copy our apricot counts data as an example:
```
 cd /lustre/haven/proj/UTK0138/yourusername/apricot_rnaseq/analysis
```

Make a remote directory on google drive (you could also do this through your web browser):
```
/nics/d/home/mstaton1/rclone-v1.53.2-linux-amd64/rclone mkdir mstaton1_gdrive:EPP622_apricot
```

We can make sure it got created:
```
/nics/d/home/mstaton1/rclone-v1.53.2-linux-amd64/rclone lsd mstaton1_gdrive:
```

Now copy our counts. Its easiest to copy either single files or whole directories, copying files using wildcards is more difficult (but you can search online for how to do it)
```
/nics/d/home/mstaton1/rclone-v1.53.2-linux-amd64/rclone copy 3_htseq mstaton1_gdrive:EPP622_apricot
```

Now you can check what transferred through the gdrive browser interface or from the command line:
```
/nics/d/home/mstaton1/rclone-v1.53.2-linux-amd64/rclone ls mstaton1_gdrive:EPP622_apricot
```


