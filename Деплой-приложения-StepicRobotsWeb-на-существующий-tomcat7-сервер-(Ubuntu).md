#### Деплой приложения StepicRobotsWeb на существующий tomcat7 сервер (Ubuntu)
Если у Вас имеется установленный tomcat7 сервер, и Вы хотите запустить на нем приложение, то необходимо выполнить следующие действия:
* Выполнить шаги из необходимых действий перед разработкой (https://github.com/qreal/qreal-web/wiki/Необходимые-действия-перед-разработкой-(Ubuntu))
* Настроить maven и tomcat для деплоя: https://github.com/qreal/qreal-web/wiki/Настройка-конфигурации-maven-и-tomcat-для-деплоя-через-maven-(Ubuntu)
* Создать папку с задачами (https://github.com/qreal/qreal-web/wiki/Формирование-папки-с-задачами-для-StepicRobotsWeb)
* Добавить в файл /etc/default/tomcat7 переменную STEPIC c путем до папки с задачами
* Перезапустить tomcat7 командой `sudo service tomcat7 restart` 
* Перейти в директорию `StepicRobotsWeb/src/main/webapp`
* Выполнить команду `sudo npm install`
* Выполнить команду `grunt`
* Перейти в директорию `StepicRobotsWeb/`
* Выполнить команду `mvn clean tomcat7:redeploy`