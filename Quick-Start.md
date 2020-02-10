Установите [Android Studio](https://developer.android.com/studio/).

Скачайте [Oracle JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html). Создайте учётную запись и скачайте архив `jdk-11.0.6_linux-x64_bin.tar.gz`.

Скопируйте скачанный архив в папку
```
sudo mkdir -p /var/cache/oracle-jdk11-installer-local
sudo cp jdk-11.0.6_linux-x64_bin.tar.gz /var/cache/oracle-jdk11-installer-local
```

Установите пакет
```
sudo apt-get purge oracle-java11-installer-local
sudo add-apt-repository ppa:linuxuprising/java
sudo apt-get update
sudo apt-get install oracle-java11-installer-local
```
Установите Oracle JDK 11 по умолчанию
```
sudo apt-get install oracle-java11-set-default-local
```

При возникновении ошибок с установкой сомтреть [сюда](https://launchpad.net/~linuxuprising/+archive/ubuntu/java).





