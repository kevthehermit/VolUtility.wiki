For installation please follow the steps for your OS as listed below. Then follow all the optional steps at the end.

## SIFT
As of the time of writing there are a couple of different distributions of SIFT V3. Bootstrap which goes on to a base build of Ubuntu 14.04, SIFT V3 distributed with FOR526 which is Ubuntu 12.04 and SIFT V3 from the SANS Website which is xx. This becomes important when selecting which repo to install mongo from so please check your have the correct version. 

    $ sudo apt-get update && sudo apt-get upgrade
    $ sudo pip install pymongo django

Follow the official steps to install the correct v3.2 on your system. (Anything 3.0 or higher will work)
https://docs.mongodb.org/v3.2/tutorial/install-mongodb-on-ubuntu/

    $ cd ~/
    $ git clone https://github.com/volatilityfoundation/volatility
    $ cd volatility
    $ sudo python setup.py install

    $ cd ~/
    $ git clone https://github.com/kevthehermit/VolUtility

******
## Ubuntu 14.04
This install has been tested on Ubuntu 14.04 x64 Both server and desktop platforms. The steps should work for later versions but are not tested. 
After successfully installing Ubuntu follow these steps to get a functional VolUtility interface.

    $ sudo apt-get update && sudo apt-get upgrade
    $ sudo apt-get install python-dev python-pip git 
    $ sudo pip install django distorm3 pymongo pycrypto 

Follow the official steps to install the correct Mongo v3.2 on your system. (Anything 3.0 or higher will work)
https://docs.mongodb.org/v3.2/tutorial/install-mongodb-on-ubuntu/

    $ cd ~/
    $ git clone https://github.com/volatilityfoundation/volatility
    $ cd volatility
    $ sudo python setup.py install

    $ cd ~/
    $ git clone https://github.com/kevthehermit/VolUtility

******
## Vagrant

******
##Docker

******
## Optional

### Yara

### VirusTotal