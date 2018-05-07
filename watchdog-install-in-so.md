``Welcome to the watchdog wiki!``
``ubuntu 14.05``

```$ export LC_ALL=C```
```$ sudo pip install -e git://github.com/brokenseal/PyV8-OS-X#egg=pyv8```
```$ git clone https://github.com/emmetio/pyv8-binaries.git```
```$ unzip pyv8-binaries/pyv8-linux64.zip (or unzip appropriate zip file based on kernal version)```
```$ mv *PyV8* src/pyv8/pyv8/.```

``Clone Watchdog repository``

``$ git clone https://github.com/flipkart-incubator/watchdog.git``
``$ cd watchdog``
``Update the subdomains.txt file with your target subdomains``

``scanme.nmap.org``
``testphp.vulnweb.com``
``Run the installation script below``

``$ sudo chmod +x install.sh``
``由于按照原有的安装脚本安装会导致安装的mongodb版本为 2.4，导致后期启动时mongodb版本低无法启动，故需要对安装脚本进行修改``

``$ vi install.sh``
``将原来的mongodb安装命令替换为如下内容``

``sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5``
``echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list``
``sudo apt-get install -y mongodb-org``



``$ sudo ./install.sh``
``* During installation, script prompts for web root directory. ``
  ``Default directory /var/www/html will be taken automatically if not provided explicitly with-in 10 secs``

``Scanning with Watchdog:``

``Watchdog can be run using following command:``
``$ sudo python run.py``

``root@projectWatchdog:/watchdog# python run.py``
``usage: run.py [-h] [-c] [-iA INVENTORY_APPEND] [-iR INVENTORY_REPLACE]``
              ``[-u {install,map,update}] [-s]``

``optional arguments:``
  ``-h, --help            show this help message and exit``
  ``-c, --config          to configure db structure``
  ``-iA INVENTORY_APPEND, --inventory-append INVENTORY_APPEND``
                        ``to append target to IP Inventory``
  ``-iR INVENTORY_REPLACE, --inventory-replace INVENTORY_REPLACE``
                        ``to replace targets in IP Inventory``
  ``-u {install,map,update}, --updateCVEs {install,map,update}``
                        ``to configure or update CVE database``
  ``-s, --start           to start scaning engine``
``Configuring CVE-DB``

``a. Install cve-db using below command (Required to run atleast once)``

``$sudo python run.py -u install``
``b. Map cves with cpes using below command [Required to run at-least once. The first run generally takes around 30~45 mins for the entire db to get populated. Recommended time: minimum 30mins]``

``$sudo python run.py -u map``
``c. Update the DB by using below command (optional / can run this once a month)``

``$sudo python run.py -u update``
``Adding new domains to the scan database:``

``Update the scan database with subdomains.txt file with new domains/IP's and run below commands``

``$ sudo python run.py -iA subdomains.txt (for appending targets to existing inventory)``

``$ sudo python run.py -iR subdomains.txt (for replacing targets in existing inventory)``
``Start Scanning:``
``$ sudo python run.py -s ``
``Frontend can be accessed from http://localhost/index.php (or replace localhost with your web server address)``
