## Getting on the ACF
1. [Request an ACF account](https://portal.nics.tennessee.edu/dd_accounts/user_choice/)
2. Request to be added to ACF-UTK0138 (This should be in a dropdown somewhere)
3. Await some notification of approval (likely an email)

## Get a shell on your laptop
* If you have an Apple
  * You have a [built in terminal called Terminal](https://support.apple.com/guide/terminal/welcome/mac)
* If you have Windows 10
  * You have a [built in terminal called Powershell](https://docs.microsoft.com/en-us/powershell/scripting/windows-powershell/starting-windows-powershell?view=powershell-7)
* Some other version of windows or Powershell not working? 
  * Try [mobaxterm](https://mobaxterm.mobatek.net/)

## Try to log into the ACF prior to class next Monday
Open your terminal and type

```
ssh yourusername@duo.acf.tennessee.edu
```
Type your password at the prompt. It won't show your typing (no dots or anything) but don't worry, its listening. Hit enter.

Next you will get a message:
```
Duo two-factor login for mstaton1

Enter a passcode or select one of the following options:

 1. Duo Push to XXX-XXX-4515

Passcode or option (1-1):
```

Type 1 and hit enter. This will send a Duo push to your phone, which you should accept.

Now you should be logged in. 

To exit, type
```
exit
```


## Readings:
      * [So you want to be a computational biologist? By Nick Loman & Mick Watson](http://www.nature.com/nbt/journal/v31/n11/full/nbt.2740.html)
      * [A Quick Guide for Developing Effective Bioinformatics Programming Skills by Joel Dudley and Atul Butte](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000589)