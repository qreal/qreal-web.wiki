#### Деплой приложения Robots_diagram на существующий tomcat7 сервер (Ubuntu)
Если у Вас имеется установленный tomcat7 сервер, и Вы хотите запустить на нем приложение, то необходимо выполнить следующие действия:
* Выполнить шаги из необходимых действий перед разработкой (https://github.com/qreal/qreal-web/wiki/Необходимые-действия-перед-разработкой-(Ubuntu))
* Установить mysql-server, mysql-client
* В mysql создать пользователя с именем user и паролем user и дать ему все права (на продакшн сервере рекоменудется сменить на что-то более безопасное здесь: https://github.com/qreal/qreal-web/blob/master/Robots_diagram/src/main/java/com/qreal/robots/config/production/ProdDataSourceConfig.java)
* Перейти в директорию `Robots_diagram/`
* В mysql выполнить команду `source setup.sql;`
* Перейти в директорию настроек maven `/home/$username/.m2/`
* Открыть файл `settings.xml` (создать, если нет)
* Написать следующее ($username и $password заменить своими значениями):
``` 
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <servers>
        <server>
            <id>TomcatServer</id>
            <username>$username</username>
            <password>$password</password>
        </server>
    </servers>

</settings>
``` 
* Перейти в директорию `/var/lib/tomcat7/conf`
* Открыть `tomcat-users.xml` от имени суперпользователя.
* В нем нужно, чтобы было следующее ($username и $password те же, что и в настройках maven):
```
<?xml version='1.0' encoding='utf-8'?>
<tomcat-users>

    <role rolename="manager"/>
    <role rolename="manager-gui"/>
    <role rolename="manager-script"/>
    <user username="$username" password="$password" roles="manager,manager-gui,manager-script" />

</tomcat-users>
```
* Перейти в директорию `Robots_diagram/src/main/webapp`
* Выполнить команду `sudo npm install`
* Выполнить команду `grunt`
* Перейти в директорию `Robots_diagram/`
* Выполнить команду `clean -Dspring.profiles.active=production tomcat7:redeploy`
