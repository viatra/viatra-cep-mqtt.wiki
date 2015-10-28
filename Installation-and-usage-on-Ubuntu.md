#### Arduino

1. Install driver: `sudo apt-get update && sudo apt-get install arduino arduino-core`
2. Copy _librxtxSerial.so_ to _/usr/lib/_

#### Mosquitto broker

1. Install docker: `sudo apt-get -y install docker.io`
2. Pull and start appropriate mosquitto image `docker run -tip 1883:1883 -p 9001:9001 toke/mosquitto`
