#### Необходимо выполнить следующие действия:

* скачать и установить JDK 8 (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* создать системную переменную JAVA_HOME с путем, куда был установлен JDK
* в переменную Path добавить путь до bin в директории JDK 
* скачать и распаковать архив Apache Maven (http://maven.apache.org/download.cgi)
* указать в системной переменной Path путь до директории bin распакованного архива
* скачать и установить nodejs (https://nodejs.org/download/)
* установить grunt-cli командой `npm install -g grunt-cli`
* перейти в директорию `SharedResources/src/main/webapp`
* выполнить команду `npm install`
* выполнить команду `grunt` для компиляции typescript в javascript
* перейти в директорию `SharedResources/`
* выполнить `mvn clean install`

