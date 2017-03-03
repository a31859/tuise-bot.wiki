Welcome to the tuise-bot wiki!


#Install
Dowload and install "RASPBIAN JESSIE WITH PIXEL"https://www.raspberrypi.org/downloads/raspbian/"
Enable WiFi + password

#Update
sudo apt-get clean
sudo apt-get update
sudo apt-get dist-upgrade

#Libraries
sudo apt-get install python-dev libxml2-dev libxslt-dev libffi-dev libssl-dev
sudo apt-get install libav-tools portaudio19-dev python-setuptools python-pip python-virtualenv 
sudo apt-get autoremove
sudo reboot

#TUIse Bot
cd /home/pi
wget https://github.com/TUIHackfridays/tuise-bot/archive/master.zip
unzip master.zip
cd  tuise-bot-master
cd config
 
#create config.cfg file:
[main]
app_id = EQE48V-22KT2GXXE8
ifttt_key = cZWBPBpnAVF2vZmasewTNw
access_key = GDNAIQODOAGUBY6JG6ZQ
secret_key = XHPM4khU+r8rRH9DHOjVTuXPSwimI2RPb1II7eSY
speech_key = AIzaSyAcalCzUvPmmJ7CZBFOEWx2Z1ZSn4Vs1gg
 
#Virtual environment
cd /home/pi/tuise-bot-master
sudo pip install --upgrade pip
sudo pip install pyvona requests pygame
mkdir venv
export VENV=/home/pi/tuise-bot-master/venv
virtualenv --system-site-packages $VENV
. $VENV/bin/activate
$VENV/bin/pip install --upgrade pip
$VENV/bin/pip install wolframalpha
$VENV/bin/pip install "pyramid==1.7.3"
$VENV/bin/pip install python-socketio
$VENV/bin/pip install eventlet
$VENV/bin/pip install lxml
$VENV/bin/pip install geopy
$VENV/bin/pip install -U pyOpenSSL