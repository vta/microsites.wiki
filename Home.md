Please clone and work on pages using `.git` workflows and request a peer review before merging to `master`.

From Jan 17th Slack #jpham_bmarkes_ghackett

```bash
#$ sudo useradd -s /bin/bash -m wordnerd
#$ sudo cp microsites.tar.gz /home/wordnerd/ -v
#$ cd /home/wordnerd
#$ sudo tar -xvzf microsites.tar.gz
#$ sudo chown `whoami`:www-data microsites -vR
#$ sudo mysql
mysql> create user wordnerd@localhost;
mysql> create database multisite;
mysql> grant all privleges on multisite.* to wordnerd@localhost;
mysql> alter user wordnerd@localhost identified by 'W0rdPr3Ss2017';
mysql> exit;
#$ sudo mysql multisite < multisite.sql
#$ sudo cp wordnerd.conf > /etc/apache2/sites-available -v
#$ sudo a2ensite wordnerd
#$ sudo apachectl -t
#$ sudo service apache2 restart
#$ sudo vim /etc/hosts
127.0.0.1	wp-1_wpmu wp-2_newservice wp-3_headways wp-4_realestate wp-5_newswheel wp-7_digitalpress
http://wp-7_digitalpres
```

<!-- @todo - cit/paste/edit snippets from logs into an official Change Mgmt. request using Ci/Cd workflow -->

# Upgrade WordPress using wp-cli from SSH terminal

Install wp-cli locally and preferably use `sudo` to symlink system-wide `/usr/local/bin/wp` or locally
[wp-cli.org](https://wp-cli.org/)


```bash
 4188  2020-01-26 23:03:49 groups wordnerd
 4189  2020-01-26 23:03:59 groups `whoami`
 4190  2020-01-26 23:04:15 lsall microsites
 4191  2020-01-26 23:05:03 sudo chown `whoami`:www-data microsites -R
 4192  2020-01-26 23:11:26 git log
 4193  2020-01-26 23:11:32 cd microsites/
 4194  2020-01-26 23:11:36 git log
 4209  2020-01-26 23:20:08 git status
 4210  2020-01-26 23:24:15 wp list
 4211  2020-01-26 23:24:25 wp --help
 4212  2020-01-26 23:26:18 wp help core
 4213  2020-01-26 23:27:09 wp core check-update
 4214  2020-01-26 23:27:19 wp core download
 4215  2020-01-26 23:27:33 wp help core
 4216  2020-01-26 23:27:50 wp core update
 4217  2020-01-26 23:30:36 wp help
 4218  2020-01-26 23:30:50 wp help plugin
 4219  2020-01-26 23:31:51 wp plugin update
 4220  2020-01-26 23:32:03 wp plugin list
 4221  2020-01-26 23:32:49 wp plugin update --all
 4222  2020-01-26 23:33:29 wp help plugin
 4224  2020-01-26 23:34:15 wp plugin list
 4225  2020-01-26 23:34:28 wp plugin deactivate updraftplus
 4226  2020-01-26 23:35:09 cd ..
 4227  2020-01-26 23:37:29 git clone https://github.com/vta/microsites.wiki.git
 4228  2020-01-26 23:37:37 sudo git clone https://github.com/vta/microsites.wiki.git
 4229  2020-01-26 23:38:08 sudo chown `whoami`:www-data microsites.wiki -R
 4230  2020-01-26 23:38:33 sudo mv microsites.wiki copydocs -v
 4231  2020-01-26 23:39:11 mkdir copydocs/snippets
 4232  2020-01-26 23:39:22 wp plugin list
 4233  2020-01-26 23:39:28 cd microsites/
 4234  2020-01-26 23:39:32 wp plugin list
 4235  2020-01-26 23:39:51 wp plugin list | tee ../copydocs/wp_plugin_list.md
 4236  2020-01-26 23:44:40 cd ../copydocs/
 4237  2020-01-26 23:44:45 git status
 4238  2020-01-26 23:45:06 git checkout -b upgrade-docs@370
 4239  2020-01-26 23:45:12 git add .
 4240  2020-01-26 23:45:15 git commit
 4241  2020-01-26 23:45:52 git push origin upgrade-docs@370 
 4242* 2020-01-27 00:07:14 
 4243  2020-01-27 00:08:51 man history
 4244  2020-01-27 00:09:51 history | tail -n 100
linuxwebexpert@ThinkPro:/home/wordnerd/copydocs$ 
```

More info about updating using `wp` commands...

On the Server export the project as all in a zip
```bash
 1029  2020-04-21 09:51:04 cd /home/wordnerd/microsites/
 1030  2020-04-21 09:51:08 wp plugin list
 1031  2020-04-21 09:51:22 wp plugin update --all
 1032  2020-04-21 09:51:38 wp plugin deactivate updraftplus
 1033  2020-04-21 09:51:57 cat wp-config.php 
 1034  2020-04-21 09:52:09 wp theme update --all
 1035  2020-04-21 09:52:33 lsall wp-content/themes/
 1036  2020-04-21 09:52:45 history
 1037  2020-04-21 09:53:47 wp mu-migration export all ~/copycenter_gh.zip --blog_id=7

```


On localhost import the exported site and rename the URL
```bash
 5943  2020-04-21 02:56:17 scp -i ~/.ssh/vta_slurp_gordon ubuntu@18.144.119.122:~/copycenter_gh.zip .
 5948  2020-04-21 02:58:17 wp mu-migration import all copycenter_gh.zip --blog_id=7 --new_url=wp-7_digitalpress
 5949  2020-04-21 02:58:44 cd wp-content/plugins/
 5950  2020-04-21 02:58:50 cd wp-print-preview
 5951  2020-04-21 02:58:52 git status
 5953  2020-04-21 02:59:23 git checkout master 
 5954  2020-04-21 02:59:28 git pull origin master 
 5955  2020-04-21 02:59:33 git fetch
 5956  2020-04-21 02:59:36 git branch -a
 5958  2020-04-21 02:59:49 cd ../../themes/
 5959  2020-04-21 02:59:52 lsall
 5960  2020-04-21 02:59:59 git pull origin master 
 5961  2020-04-21 03:00:03 lsall
```

# Updating the Server
To ensure that our server work with the latest WordPress updates, we need to upgrade Ubuntu & PHP to the latest
 versions.
```bash
sudo apachectl -t -D DUMP_MODULES
sudo apachectl -t -D DUMP_VHOSTS
sudo apt-mark hold php7.1*
sudo apt-mark hold php7.2*
sudo apt-mark unhold php7.3*
sudo apt-get dist-upgrade
sudo update-alternatives php
sudo update-alternatives --help
sudo update-alternatives --list php
dpkg -l | | grep ii | grep php7.1 | tee php_choices.log
dpkg -l | grep ii | grep php7.1 | tee php_choices.log
dpkg -l | grep ii | grep php | tee php_choices.log
sudo dpkg -l | grep ii | grep php | tee php_choices.log
sudo apt-mark unhold php7.1*
sudo dpkg -l | grep ii | grep php | tee php_choices.log
sudo dpkg -l | grep ii | grep php | awk '{print $2}' | tee php_list.log
lsall
cd ~/
sudo dpkg -l | grep ii | grep php | awk '{print $2}' | tee php_list.log
cat php_list.log
sudo vim php_list.log
sudo cat php_list.log | tr '\n' ' '
sudo apt-get install `cat php_list.log | tr '\n' ' '`
sudo vim php_list.log
cat php_list.log
sudo apt-get install `cat php_list.log | tr '\n' ' '`
sudo update-alternatives --list php
sudo update-alternatives --set php
sudo update-alternatives --set php /usr/bin/php7.3
sudo a2disconf php7.1-fpm
sudo a2enconf php7.3-fpm
sudo apachectl -t
sudo service apachectl restart
sudo service php7.1-fpm stop && sudo service php7.3-fpm start && sudo service apache2  restart
```

Here is a list of useful system checks. This can come in handy before **AND** after major system updates.
```bash
# Check all the stuff installed, loaded, exited, or waiting to start or end...
sudo systemctl --full      

# Check the free disk space, devices, and snaps in use
df -h                       

# Check the memory and presence of a swap file
free -m                    

# Check the installed packages
sudo dpkg -l               

# Check the logs 
cd /var/log/ && lsall      

# Check the file mount points
cat /etc/fstab             

# Check for AWS command line tool   
aws-cli --help            
dpkg -l | grep -i aws

# Check the running processes, free memory, processor loads, etc...
top                        

# Manual for system commands
man update-rc.d
man systemctl                

# Check for /swapfile and it's size...
ls -lasthr / | grep swap 

# Tell everyone logged in that we are rebooting as required by kernel updates...
wall "Timber - and let's check again - then it's your turn James... - repeat what we did yesterday - sort of... ask me first on Slack"
sudo reboot                 

# Wall Reading
history 
```
