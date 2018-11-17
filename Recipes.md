![NuKeeper Logo](https://github.com/NuKeeperDotNet/NuKeeper/blob/master/assets/NuKeeperTopBar.jpg)

# Recipes for running NuKeeper

The other pages give examples of running NuKeeper on your command line. But Nukeeper is most useful as _automation_ that can make pull requests or calculate metrics unattended. Here are examples.

## NuKeeper in a docker container

[Our docker image is here](https://hub.docker.com/r/nukeeper/nukeeper/). It is based on [this dockerfile](https://github.com/NuKeeperDotNet/NuKeeper/blob/master/Docker/Dockerfile).

Inside the dockerfile you will want to do something like this:

```docker
RUN git config --global user.email $GIT_USER_EMAIL
RUN git config --global user.name $GIT_USER_NAME
RUN nukeeper ....
```

It may also be useful to keep your token in the environment var `NuKeeper_github_token` or `NuKeeper_azure_devops_token` in this case.

## NuKeeper on an AWS EC2 machine

### Preparing the machine

Sign into AWS console, go to EC2.  
Launch a new instance. I use a the `.NET Core 2.1 with Ubuntu Server 18.04 - Version 1.0 - ami-14fb1073` machine image, and `t2 micro` type.  
Take care to save a new key or use an existing key pair, as you will need to connect over `ssh`. We can call this e.g. `awskeypair.pem`, saved locally.  
The machine has a "Public DNS" in the form `ec2-serial.region.compute.amazonaws.com`.  
When it starts, I can connect to it with ssh (in WSL) using e.g. `ssh -i ~/.ssh/awskeypair.pem ubuntu@ec2-serial.region.compute.amazonaws.com`. In fact I make a local batch file for this.  

When I log in for the first time, I see text like this on the command line:

```text
119 packages can be updated.
17 updates are security updates.

*** System restart required ***
```

So we will apply updates, set up NuKeeper and then restart the machine for the first, and hopefully last time.

I execute:

```bash
# updates
sudo apt-get update
sudo apt-get upgrade

# install necessary dependencies
sudo apt-get install libcurl3

# necessary global git config
git config --global user.name "NuKeeper Bot"
git config --global user.email "NuKeeper@MyEmailDomain.com"

# install nukeeper
dotnet tool install --global nukeeper

# restart
sudo shutdown -r now
```

This takes a while, and you will have to confirm a few times, and then the machine restarts. After connecting again, I can check for NuKeeper's successful install with:

```bash
# is dotnet installed?
dotnet --version
# is nukeeper installed in dotnet?
dotnet tool list --global
# can nukeeper run and show help?
nukeeper
```

### NuKeeper self-update

`pwd` shows that I am in the user's home directory, i.e. `/home/ubuntu`. I will keep bash script files here.

First I set up a daily check for an update to NuKeeper. It is in the file  `~/toolupdate` and the contents are

```bash
#!/bin/bash
dotnet tool update --global nukeeper
```

Then I make it executable: `chmod ugo+x toolupdate`. I confirm that it can run with `./toolupdate`.
The output should be something like:

```text
Tool 'nukeeper' was reinstalled with the latest stable version (version '0.9.2').
```

Then I schedule this to run first thing daily:
`crontab -e` and replace the contents of the cron schedule with:

```crontab
MAILTO=""
0 01 * * * /home/ubuntu/toolupdate >> /var/log/nukeeper/toolupdate.log 2>&1
```

This requires a place to store log file for the output, and we use a directory in the standard place, under `/var/log/`.
so I create it and make it writable with

```bash
sudo mkdir /var/log/nukeeper
sudo touch /var/log/nukeeper/toolupdate.log
sudo chmod ugo+rw /var/log/nukeeper/toolupdate.log
```

### NuKeeper runs

Now I can finally make NuKeeper run to keep my code new.

e.g. I make a file called `awswatchmanupdateaws`, to check the `AwsWatchman` project for updates to `AWSSDK.*` libraries and make a consolidated PR for these. It contains:

```bash
#!/bin/bash
/home/ubuntu/.dotnet/tools/nukeeper repo https://github.com/justeat/AwsWatchman mygithubtoken --maxpr 30 --include ^AWSSDK. --consolidate --logfile /var/log/nukeeper/awswatchmanupdateaws.log
```

The batch file is marked executable with `chmod ugo+x awswatchmanupdateaws`.
Note that I output to a new log file, in the same directory. I make the log file with:

```bash
sudo touch /var/log/nukeeper/awswatchmanupdateaws.log
sudo chmod ugo+rw /var/log/nukeeper/awswatchmanupdateaws.log
```

It also gets a line in the crontab to run it daily:

```crontab
0 02 * * * /home/ubuntu/awswatchmanupdateaws
```

I do another one called `awswatchmanupdate` which does updates to all other packages:

```bash
#!/bin/bash
/home/ubuntu/.dotnet/tools/nukeeper repo https://github.com/justeat/AwsWatchman mygithubtoken --maxpr 3 --exclude ^AWSSDK.  --logfile /var/log/nukeeper/awswatchmanupdate.log
```

It is also marked executable with `chmod ugo+x awswatchmanupdate`. And a log file. And it also has a crontab for a daily run at a different time:

```crontab
0 03 * * * /home/ubuntu/awswatchmanupdate
```

You can of course test these by running them, e.g.

```bash
 ./awswatchmanupdateaws
 cat /var/log/nukeeper/awswatchmanupdateaws.log
```

I also do the "self-maintenance" on NuKeeper like this:

```bash
#!/bin/bash
/home/ubuntu/.dotnet/tools/nukeeper repo https://github.com/NuKeeperDotNet/NuKeeper.git mygithubtoken --logfile /var/log/nukeeper/nukeeperupdate.log
```

Still to do: I should look into running `logrotate` daily to manage that log file.
