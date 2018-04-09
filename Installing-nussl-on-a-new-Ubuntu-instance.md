Here are the steps to getting the current `nussl` version from github running on a brand new Ubuntu install (like an EC2 instance). This guide was written after testing on Ubuntu Xenial.

1.	`sudo apt-get update`
2.	`sudo apt-get install build-essential`
3.	`sudo apt-get install python2.7`
4.	`sudo apt-get install python-tk`
5.	`sudo apt-get install ffmpeg`
6.	Get pip (https://pip.pypa.io/en/stable/installing/)

    a. `wget https://bootstrap.pypa.io/get-pip.py`
7.	`pip install virtualenv` (OPTIONAL)
8.	make `virtualenv` and enter it (OPTIONAL)
9.	git clone nussl (select your favorite branch)
10.	`pip install -r requirements.txt`
11.	Install melodia (OPTIONAL)

    a. https://www.upf.edu/web/mtg/melodia
12.	Install `pytorch` (OPTIONAL)
13.	`nussl` should be good to go