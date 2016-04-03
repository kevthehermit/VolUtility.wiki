For installation please follow the steps for your OS as listed below. Then follow all the optional steps at the end.

**Table of Contents**

- [Ubuntu 14.04](Installation#ubuntu-1404)
- [SIFT](Installation#sift)
- [Vagrant](Installation#vagrant)
- [Docker](Installation#docker)
- [Optional](Installation#optional)
    - [Yara](Installation#yara)
    - [VirusTotal](Installation#virustotal)
- [Upgrade](Installation#upgrade)

## Ubuntu 14.04
This install has been tested on Ubuntu 14.04 x64 Both server and desktop platforms. The steps should work for later versions but are not tested. 
After successfully installing Ubuntu follow these steps to get a functional VolUtility interface.

    $ sudo apt-get update && sudo apt-get upgrade
    $ sudo apt-get install python-dev python-pip git 
    $ sudo pip install django distorm3 pymongo pycrypto 

Follow the official steps to install the correct Mongo v3.2 on your system. (Anything 3.0 or higher will work)
https://docs.mongodb.org/v3.2/tutorial/install-mongodb-on-ubuntu/

We need volatility 2.5 or later.

    $ cd ~/
    $ git clone https://github.com/volatilityfoundation/volatility
    $ cd volatility
    $ sudo python setup.py install

Get VolUtility

    $ cd ~/
    $ git clone https://github.com/kevthehermit/VolUtility

******
## SIFT
As of the time of writing there are a couple of different distributions of SIFT V3. Bootstrap which goes on to your own build of Ubuntu 14.04, SIFT V3 distributed with FOR526 which is Ubuntu 12.04 and SIFT V3 from the SANS Website which is Ubuntu 14.04. This becomes important when selecting which repo to install mongo from so please check your have the correct version. 

    $ sudo apt-get update && sudo apt-get upgrade
    $ sudo pip install pymongo django

Follow the official steps to install the correct v3.2 on your system. (Anything 3.0 or higher will work)
https://docs.mongodb.org/v3.2/tutorial/install-mongodb-on-ubuntu/

We need volatility 2.5 or later.

    $ cd ~/
    $ git clone https://github.com/volatilityfoundation/volatility
    $ cd volatility
    $ sudo python setup.py install

Get VolUtility

    $ cd ~/
    $ git clone https://github.com/kevthehermit/VolUtility

******
## Vagrant

Vagrantfile can be found in the repo - https://github.com/kevthehermit/VolUtility/blob/master/Vagrantfile

Builds a debian/jessie64 OS with all dependancies. 
Web interface can be found on http://192.168.56.101:8765 after vagrant up

******
##Docker

Coming Soon 

******
## Optional

### Yara

Check the site for the latest build and instructions
https://yara.readthedocs.org/en/latest/gettingstarted.html#compiling-and-installing-yara

    $ sudo apt-get install automake libtool

    $ wget https://github.com/plusvic/yara/archive/v3.4.0.tar.gz
    $ tar zxf v3.4.0.tar.gz
    $ cd yara-3.4.0
    $ ./bootstrap.sh
    $ ./configure
    $ make
    $ sudo make install

    $ cd yara-python
    $ sudo python setup.py install
    $ sudo ldconfig
    

### VirusTotal

To make full use of the virustotal features you need your own API Key. These can be obtained for free from https://virustotal.com

Once you have your key create a file named vt_key.py in the VolUtility folder. Edit the file and add the following line

    API_KEY = 'yourkeygoeshere'

## Upgrade

### from source
To upgrade from source simply stop VolUtility cd in the folder and run. 

    git pull
    
This will fetch the latest version

### From release
Download the latest release pacakge and replace your old VolUtility folder with contents from the new one. 