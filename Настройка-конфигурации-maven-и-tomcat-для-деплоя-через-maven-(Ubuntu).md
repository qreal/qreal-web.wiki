#### Для настройки необходимо выполнить следующие действия:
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