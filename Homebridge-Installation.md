# INSTALLATION

**Voraussetzungen für Homebridge:**

**System aktualisieren:**

`sudo apt-get update    
sudo apt-get upgrade`

`GCC 4.8 gcc --version`

**Installieren von gcc 4.8 falls benötigt:**

`sudo apt-get install gcc-4.8 g++-4.8`

`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 20`    
`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50`    
`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 20`    
`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50`    

**Node Version Checken (5.0.0):**

`node -v`

**Node installieren, falls nötig:**

Raspberry Pi 2 Model B:

`wget https://nodejs.org/dist/v5.0.0/node-v5.0.0-linux-armv7l.tar.gz`    
`tar -xzf node-v5.0.0-linux-armv7l.tar.gz `    
`cd node-v5.0.0-linux-armv7l `    
`sudo cp -R * /usr/local/`   

**Avahi installieren**

`sudo apt-get install libavahi-compat-libdnssd-dev`

**Install Kerberos dev libraries**

`sudo apt-get install libkrb5-dev`


**Homebridge Installieren:**

`npm install -g homebridge`

**Shim von Justme-1968 installieren:**

`npm install -g homebridge-fhem` (evtl mit sudo)

config.json in den Ordner /home/.homebrige kopieren

**Homebridge starten:**

`homebridge`


**Autostartskript:**

`sudo nano /etc/init.d/homebridge`

dort den inhalt vom homebridge-file einfügen

`sudo chmod 755 /etc/init.d/homebridge`    
`sudo update-rc.d homebridge defaults`

danach startet homebridge automatisch. Folgende Kommandos stehen zur Verfügung: 

`sudo /etc/init.d/homebridge start`    
`sudo /etc/init.d/homebridge stop`    
`sudo /etc/init.d/homebridge status`    
`sudo /etc/init.d/homebridge restart`

Logs:

`tail -f /var/log/homebridge.log`    
`tail -f /var/log/homebridge.err`

**Update:**

`npm update -g`

Wenn nur Homebridge geupdatet werden soll:

`npm update -g homebridge-fhem`