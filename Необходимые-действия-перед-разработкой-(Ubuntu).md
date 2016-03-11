#### Необходимо выполнить следующие действия:

* установить JDK 8 (http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa)
* установить Apache Maven (`sudo apt-get install maven`)
* установить npm (`sudo apt-get install npm`), nodejs (`sudo apt-get install nodejs`)
* установить grunt-cli (`sudo npm install -g grunt-cli`)
* перейти в директорию `SharedResources/src/main/webapp`
* выполнить команду `sudo npm install` (при появлении ошибки `/usr/bin/env: node: No such file or directory`, сделать следующее: `sudo ln -s /usr/bin/nodejs /usr/bin/node`)
* выполнить команду `grunt` для компиляции typescript в javascript 
* перейти в директорию `SharedResources/`
* выполнить `mvn clean install`

