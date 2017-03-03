Welcome to the tuise-bot wiki!


#Install
Dowload and install "RASPBIAN JESSIE WITH PIXEL"https://www.raspberrypi.org/downloads/raspbian/"<br>
Enable WiFi + password<br>

#Update
sudo apt-get clean<br>
sudo apt-get update<br>
sudo apt-get dist-upgrade<br>

#Libraries
sudo apt-get install python-dev libxml2-dev libxslt-dev libffi-dev libssl-dev<br>
sudo apt-get install libav-tools portaudio19-dev python-setuptools python-pip python-virtualenv<br>
sudo apt-get autoremove<br>
sudo reboot<br>

#TUIse Bot
cd /home/pi<br>
wget https://github.com/TUIHackfridays/tuise-bot/archive/master.zip<br>
unzip master.zip<br>
cd  tuise-bot-master<br>
cd config<br>
 
#create config.cfg file:
[main]<br>
app_id = EQE48V-22KT2GXXE8<br>
ifttt_key = cZWBPBpnAVF2vZmasewTNw<br>
access_key = GDNAIQODOAGUBY6JG6ZQ<br>
secret_key = XHPM4khU+r8rRH9DHOjVTuXPSwimI2RPb1II7eSY<br>
speech_key = AIzaSyAcalCzUvPmmJ7CZBFOEWx2Z1ZSn4Vs1gg<br>
 
#Virtual environment<br>
cd /home/pi/tuise-bot-master<br>
sudo pip install --upgrade pip<br>
sudo pip install pyvona requests pygame<br>
mkdir venv<br>
export VENV=/home/pi/tuise-bot-master/venv<br>
virtualenv --system-site-packages $VENV<br>
. $VENV/bin/activate<br>
$VENV/bin/pip install --upgrade pip<br>
$VENV/bin/pip install wolframalpha<br>
$VENV/bin/pip install "pyramid==1.7.3"<br>
$VENV/bin/pip install python-socketio<br>
$VENV/bin/pip install eventlet<br>
$VENV/bin/pip install lxml<br>
$VENV/bin/pip install geopy<br>
$VENV/bin/pip install -U pyOpenSSL<br>