## Настройка окружения
Вам понадобится:
* OpenJDK
* Node.js
* React Native
* Android Studio

### Установка OpenJDK
```
sudo apt-get install openjdk-8-jdk
```
Добавьте переменную окружения `JAVA_HOME` в `$HOME/.bashrc`
```
echo "export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64" >> ~/.bashrc
source ~/.bashrc
```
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





