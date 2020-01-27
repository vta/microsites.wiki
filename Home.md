Please clone and work on pages using `.git` workflows and request a peer review before merging to `master`.

From Jan 17th Slack #jpham_bmarkes_ghackett

```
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


```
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

