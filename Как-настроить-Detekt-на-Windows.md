
1. Качаем jdk по ссылке https://www.oracle.com/java/technologies/downloads и устанавливаем.

2. Создаем среду: 
 - на иконке "Этот компьютер" жмем пкм, выбираем "свойство"
 - жмем на кнопку "Дополнительные параметры системы" ![Дополнительные параметры системы](https://disk.yandex.ru/i/KjzQG-2xMdS6Ig)
 - в новом окне жмем "Переменные среды" ![Переменные среды](https://disk.yandex.ru/i/-s3hHzL6lSaCnA)
 - затем в разделе "Системные перем." жмем кнопку "создать"
 - в графе имя перемен. вводим "JAVA_HOME", в графе значение перемен. указываем путь где лежит jdk 
 - сохраняем ![Создание перемен.](https://disk.yandex.ru/i/L5bQ-zWC-yUDhw)

3. Настраиваем студию:
 - проходим по пути File -> Project Structure -> SDK Location -> Gradle Settings ![android studio](https://disk.yandex.ru/i/QxZ4XNWodlKa2A)
 - в графе "Gradle User Home"  указываем путь до jdk ![gradle jdk](https://disk.yandex.ru/i/D-vdUSRl-wz5tA)
 - так же указываем путь в графе "Gradle JDK" ![gradle jdk1](https://disk.yandex.ru/i/Ufa7FChs7bSMXw) ![gradle jdk 2](https://disk.yandex.ru/i/EQ1u6QUhNT69Mg)
 - перезапускаем студию

4. как пользоваться:
 - открываем "Terminal"
 - вводим команду -> ./gradlew detektAll 
(![terminal](https://disk.yandex.ru/i/ed4UPS9aZFw00A))

фото тут: https://disk.yandex.ru/d/1k-FU99Y9dkAkQ

