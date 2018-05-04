Welcome to the watchdog wiki!
ubuntu 14.05

$ export LC_ALL=C
$ pip install -e git://github.com/brokenseal/PyV8-OS-X#egg=pyv8
$ git clone https://github.com/emmetio/pyv8-binaries.git
$ unzip pyv8-binaries/pyv8-linux64.zip (or unzip appropriate zip file based on kernal version)
$ mv *PyV8* src/pyv8/pyv8/.

Clone Watchdog repository

$ git clone https://github.com/flipkart-incubator/watchdog.git
$ cd watchdog
Update the subdomains.txt file with your target subdomains

scanme.nmap.org
testphp.vulnweb.com
Run the installation script below

$ sudo chmod +x install.sh
由于按照原有的安装脚本安装会导致安装的mongodb版本为 2.4，导致后期启动时mongodb版本低无法启动，故需要对安装脚本进行修改

$ vi install.sh
将原来的mongodb安装命令替换为如下内容

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt-get install -y mongodb-org



$ sudo ./install.sh
* During installation, script prompts for web root directory. 
  Default directory /var/www/html will be taken automatically if not provided explicitly with-in 10 secs
