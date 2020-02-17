## Настройка окружения
Вам понадобится:
* Open/Oracle JDK
* Node.js
* React Native
* Android Studio

### Установка JDK
Установите _Open JDK_ или _Oracle JDK_.

#### Open JDK

```
sudo apt-get install openjdk-8-jdk
echo "export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64" >> ~/.bashrc
source ~/.bashrc
```
#### Oracle JDK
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

При возникновении ошибок с установкой смотрите [сюда](https://launchpad.net/~linuxuprising/+archive/ubuntu/java).
### Установка Node.js

```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```
В случае проблем с установкой смотрите [сюда](https://github.com/nodesource/distributions).

### Установка React Native
```
npm install -g react-native-cli 
```

### Установка Android Studio
Установите [Android Studio](https://developer.android.com/studio/).

Открыть и установить Android SDK.

Для виртуального устройства
```
sudo apt-get install qemu-kvm
adduser `whoami` kvm
```
Разлогиниться и залогиниться обратно.

Добавить новое виртуальное устройство в студии.

Прописать пути в `$HOME/.bashrc`
```
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

## Запуск
```
react-native start
react-native run-android
```





