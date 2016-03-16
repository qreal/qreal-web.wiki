##### Для сборки необходимо выполнить следующие действия:
* Выполнить шаги из необходимых действий перед разработкой (https://github.com/qreal/qreal-web/wiki/Необходимые-действия-перед-разработкой-(Ubuntu))
* Создать папку с задачами (https://github.com/qreal/qreal-web/wiki/Формирование-папки-с-задачами-для-StepicRobotsWeb)
* Перейти в директорию `StepicRobotsWeb/src/main/webapp`
* Выполнить команду `sudo npm install`
* Выполнить команду `grunt`
* Перейти в директорию `StepicRobotsWeb/`
* Выполнить `mvn clean tomcat7:run-war` (если все закончится успешно, можно перейти по ссылке [localhost:8080/StepicRobotsWeb/](http://localhost:8080/StepicRobotsWeb/)). *Для запуска tomcat на другом порте, например, на 8081, выполнить* `mvn clean -Dmaven.tomcat.port=8081 tomcat7:run-war`

##### Работа после сборки:
* Для обновления приложения при любом изменении необходимо пересобирать приложение (почему так подробнее описано в секции ["Общая архитектура проекта"](https://github.com/qreal/qreal-web/wiki/Общая-архитектура))
* При изменении typescript файлов перед пересборкой также необходимо скомпилировать typescript в javascript при помощи команды `grunt` в директории `StepicRobotsWeb/src/main/webapp`