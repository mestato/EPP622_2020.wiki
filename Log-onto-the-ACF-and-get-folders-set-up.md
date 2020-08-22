First, open your terminal program. Next log into the ACF with this command (substituting your own username)

```
ssh yourusername@duo.acf.tennessee.edu
```

Lets learn a few commands right now! First find out who you are:
```
whoami
```

Find out what computer you are on:
```
uname -a
```

The computer name should have the word "login" on it, for example "acf-login6"

Find out where you are:
```
pwd
```

You should be in your home folder:
```
/nics/d/home/mstaton1
```

We are going to request access to a computer other than the login node:

```
qsub -I -A ACF-UTK0138 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount
```

Now we should be on a different computer. Lets test that by checking what computer we are on:
```
uname -a
```
You should get something like acf-bc008


Now we need to get the data for our lesson
```
wget http://swcarpentry.github.io/shell-novice/data/data-shell.zip
```



