# 1. Установка Dev окружения

## 1.1. Инструменты

### 1.1.1. Подготовка

Перед установкой самих инструментов нужно поставить все что перечисленно по [ссылке](https://hyperledger.github.io/composer/latest/installing/installing-prereqs.html)

* __Operating Systems__: Ubuntu Linux 14.04 / 16.04 LTS (both 64-bit), or Mac OS 10.12
* __Docker Engine__: Version 17.03 or higher
* __Docker-Compose__: Version 1.8 or higher
* __Node__: 8.9 or higher (note version 9 is not supported)
* __npm__: v5.x
* __git__: 2.9.x or higher
* __Python__: 2.7.x

Самое актуальное описание как ставить непосредственно инструменты Hyperledger Fabric находиться [здесь](https://hyperledger.github.io/composer/latest/installing/development-tools)

Вначале ставим инструменты доступные из командной строки (CLI).

```shell
npm install -g composer-cli
npm install -g composer-rest-server
npm install -g generator-hyperledger-composer
npm install -g yo
npm install -g composer-playground
```

Потом ставим dev окружение для Hyperledger Fabric (скрипты, которые скачают и настроют контейнеры докера для HF (Hyperledger Fabric)

```shell
mkdir ~/fabric-tools && cd ~/fabric-tools
curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.tar.gz
tar -xvf fabric-dev-servers.tar.gz
./downloadFabric.sh
```

### 1.1.2. Управление контейнерами

#### 1.1.2.1. Запуск

```shrll
cd ~/fabric-tools
./startFabric.sh
```

#### 1.1.2.2. Добавление карточки админа

```shell
cd ~/fabric-tools
./createPeerAdminCard.sh
```

#### 1.1.2.3. Остановка

```shell
cd ~/fabric-tools
./stopFabric.sh
```

#### 1.1.2.4. Запуск песочницы

```shell
composer-playground
```

Сама песочница доступна по адресу [http://localhost:8080/login](http://localhost:8080/login)
Необходимо чтобы была как минимум одна карточка создана (хотя бы админа)

## 1.2. IDE

Рекомендуется использовать [VSCode](https://code.visualstudio.com/)
После установки нужно поставить плагин для Hyperledger. Для этого
* Запустить VSCode
* Нажать кнопку Extensions
* Набрать "composer" в строке поиска
* Нажать Install рядом с плагином Hyperledger Composer 
![hyperledger plugin](img/hyperledger/image6.png)
* После установки нажать кнопку Reload 

# 2. Создание заготовки проекта

```shell
yo hyperledger-composer
```

Далее есть варианты
* __Angular__ - заготовка для веб проекта
* __Business Network__ - проект, который будет деплоиться в fabric
* __Model__ - модель данных

## 2.1. Модель

Создает только модель, не создает настройки для всего решения
Выбираем __Model__
Вводим название проекта (например softeq-stars), описание, имя автора, email, итд
_Namespace_ - важный параметр, он будет префиксом для ассетов, транзакций итд.
Создается простая модель - заглушка с примером участника, ассета и транзакции

## 2.2 Business Network

Создает каркас приложения для HF
* модель ___models/___
* правила для ролей ___permissions.acl___
* пример тестов ___test/___ и ___features/___
* код транзакции ___lib/___

## 2.3 Angular
Создает каркас фронтенд приложения.

## 2.4 Упаковка приложения

```shell
composer archive create -t dir -n softeq-stars/
```

* -t - sets type of packaging
* -n - path to sources

Теперь можно загрузить этот архив в песочницу и поиграть

# 3. Развертывание приложения в dev окружении

Далее будем считать что карточка админа уже создана и имеет название ___PeerAdmin@hlfv1___. Также будем считать что приложение уже собрано - пусть это будет версия 0.0.2 для softeq-stars (архив будет носить название ___softeq-stars_@_0.0.2.bna___

## 3.1 Деплой и запуск

Установка версии - после этого можно будет только залить обновленную версию (удалить нельзя)

```shell
composer network install -a softeq-stars@0.0.2.bna -c PeerAdmin@hlfv1
```

Старт приложения (делается только один раз - потом только обновление)

```shell
composer network start --networkName softeq-stars --networkVersion 0.0.2 --networkAdmin admin --networkAdminEnrollSecret adminpw --card PeerAdmin@hlfv1 --file networkadmin.card
```

После этого будет сгенерирован файл - карта для доступа в сеть как админ

Импортируем карту

```shell
composer card import --file networkadmin.card
```

## 3.2 Проверка 

Проверим что карта импортирована

```shell
composer card list
```

Проверим что карта работает и ей можно подсоединиться к сети

```shell
composer network ping -c admin@softeq-stars
```

## 3.3 Обновление

Устанавливаем новую версию (заливаем)

```shell
composer network install -a softeq-stars@0.0.2.bna -c PeerAdmin@hlfv1
```

Даем команду обновиться до новой версии

```shell
composer network upgrade -c PeerAdmin@hlfv1 -n softeq-stars -v 0.0.2
```

## 3.4 Перезапуск

После остановки HF и повторного запуска приложение не будет ни установлено ни запущено. Нужно заново пройти все этапы. В дополнение перед импортом карты нужно удалить ранее добавленную.

```shell
composer network install -a softeq-stars@0.0.2.bna -c PeerAdmin@hlfv1
composer network start --networkName softeq-stars --networkVersion 0.0.2 --networkAdmin admin --networkAdminEnrollSecret adminpw --card PeerAdmin@hlfv1 --file networkadmin.card 
composer card delete -c admin@softeq-stars
composer card import --file networkadmin.card
composer network ping -c admin@softeq-stars
```

# 4. REST Сервер

# 4.1 Однопользовательский режим без аутентификации

Сервер может работать в однопользовательском режиме и многопользовательском
В однопользовательском - все команды будут выполняться от лица одного пользователя, чья карта была указана при старте
Пример такого запуска:

```shell
composer-rest-server -c admin@softeq-stars
```

Сам сервер будет работать на [http://localhost:3000](http://localhost:3000)
Также будет доступен веб интерфейс для тестирования эндпоинтов по ссылке [http://localhost:3000/explorer](http://localhost:3000/explorer)
если добавить ключ ___-t true___ - то будет https (c самоподписанным сертификатом)

## 4.2 Настройка Passport (аутентификации на рест сервере)

Добавим аутентификацию на сервер. Используется библиотека Passport.
Вначале нужно выбрать и поставить чем будем логиниться (стратегию)
Варианты можно посмотреть [тут](http://www.passportjs.org/packages/)

### 4.2.1 GitHub

Вначале нужно поставить коннектор для github

```shell
npm install -g passport-github
```

Потом нужно создать приложение в самом github. Зайти в профиль.
![img](img/hyperledger/image12.png)

В настройки
![img](img/hyperledger/image22.png)

Настройки разработчика
![img](img/hyperledger/image15.png)

Создать новое приложение
![img](img/hyperledger/image9.png)

Настроить приложение. Важно: нужно указать правильный callback URL 
![img](img/hyperledger/image2.png)

Скопировать Client ID и Client Secret. Они понадобятся в скрипте для запуска.
![img](img/hyperledger/image18.png)

Создать скрипт для запуска введя в него правильные параметры (Client ID и Client Secret)

```shell
#!/bin/bash
export COMPOSER_CARD=admin@softeq-stars
export COMPOSER_NAMESPACES=never
export COMPOSER_AUTHENTICATION=true
export COMPOSER_PROVIDERS='{
 "github": {
   "provider": "github",
   "module": "passport-github",
   "clientID": "eeef2b11b9dcdff287b2",
   "clientSecret": "581671ca0c4694a40be2d8682869565012d0c4cc",
   "authPath": "/auth/github",
   "callbackURL": "/auth/github/callback",
   "successRedirect": "/",
   "failureRedirect": "/"
 }
}'
composer-rest-server -t true
```

Запустить скрипт. Теперь сервер доступен по адресу [https://localhost:3000/explorer](https://localhost:3000/explorer) но запросы будут выдавать что нет авторизации. Для авторизации нужно перейти на страницу [https://localhost:3000/auth/github](https://localhost:3000/auth/github) и войти через github. Теперь запросы будут выполняться

### 4.2.2 Google

Вначале нужно поставить коннектор для google oauth2

```shell
npm install -g passport-google-oauth20
```

Потом перейти в [консоль Google](https://console.developers.google.com/projectselector/apis/dashboard)
Откроется такое окно. Нужно выбрать вариант Create.
![img](img/hyperledger/image16.jpg)

Ввести название приложения и нажать Create
![img](img/hyperledger/image4.jpg)

Далее нужно добавить апи для входа через Google+. Нажимаем __ENABLE APIS AND SERVICES__
![img](img/hyperledger/image11.jpg)

В строке поиска вводим "Google+"
![img](img/hyperledger/image1.jpg)

Нажимаем на Google+ API
![img](img/hyperledger/image5.jpg)

Нажимаем ENABLE и ждем пока активируется (несколько секунд)
![img](img/hyperledger/image7.jpg)

Заходим в Credentials
![img](img/hyperledger/image8.jpg)

Выбираем вторую вкладку
![img](img/hyperledger/image13.jpg)

Вводим Product name (без этого не создаются ключи для логина)
![img](img/hyperledger/image21.jpg)

Выбираем первую вкладку на нажимаем Create credentials
![img](img/hyperledger/image3.jpg)

Выбираем пункт OAuth client ID
![img](img/hyperledger/image19.jpg)

Выбираем пункт Web applicaiton
![img](img/hyperledger/image20.jpg)


Вводим параметры
__Authorized JavaScript Origins__: https://localhost:3000
__Authorized redirect URIs__: https://localhost:3000/auth/google/callback 
![img](img/hyperledger/image14.jpg)

Должно получиться вот так
![img](img/hyperledger/image17.jpg)

Нажимаем Create и в появившемся окне копируем client ID и client secret
![img](img/hyperledger/image10.jpg)

Теперь нужно создать скрипт для запуска, введя в него правильные параметры (Client ID и Client Secret)

```shell
export COMPOSER_CARD=admin@softeq-stars
export COMPOSER_NAMESPACES=never
export COMPOSER_AUTHENTICATION=true
export COMPOSER_PROVIDERS='{
 "google": {
   "provider": "google-oauth20",
   "module": "passport-google-oauth20",
   "clientID": "496312603040-r5bkelsij1d2f763iq3bfall3e0bqdi3.apps.googleusercontent.com",
   "clientSecret": "h5-mVDwYVIfpBvog8UikHdMX",
   "authPath": "/auth/google",
   "callbackURL": "/auth/google/callback",
   "successRedirect": "/",
   "failureRedirect": "/",
   "scope": "email"
 }
}'
composer-rest-server -t true
```

Запустить скрипт. Теперь сервер доступен по адресу [https://localhost:3000/explorer](https://localhost:3000/explorer) но запросы будут выдавать что нет авторизации. Для авторизации нужно перейти на страницу [https://localhost:3000/auth/google](https://localhost:3000/auth/google) и войти через google+. Теперь запросы будут выполняться

## 4.3 Многопользовательский режим

В многопользовательском режиме карточки для каждого пользователя свои и импортируются через апи в базу. Будем использовать MongoDB. Вначале нужно ее [установить](https://docs.mongodb.com/manual/installation/). Также возможно вам захочется посмотреть что находиться внутри базы - для этого можно использовать такой [инструмент](https://robomongo.org/download)

### 4.3.1 Установка коннектора

Нужно поставить коннектор для рест сервера, чтобы он мог соединиться с базой

```shell
npm install -g loopback-connector-mongodb
```

### 4.3.2 Подготовка базы

Запуск MongoDB (предполагается что папка data уже создана там где происходит запуск, можно не указывать путь - тогда будет использован по умолчанию)

```shell
mongod --dbpath ./data/
```

Теперь нужно создать базу и добавить в нее пользователя для авторизации. Скрипт нужно скопировать в терминал или выполнить пошагово





















































































































































































































































































 
 
 
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
    
  
    
  
  
  
  
  
  
  
  
 
  
  
  
  
  
  
  
  
  
  
  
  
  
  
 
  
    
 
  
  
  
  
  
 
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
 
mongo
use wallet
db.createUser(
  {
    user: "walletadmin",
    pwd: "password",
    roles: [ "readWrite", "dbAdmin" ]
  }
)
exit

4.3.3 Запуск рест сервера в многопользовательском режиме
Для запуска рест сервера можно использовать следующий скрипт
#!/bin/bash
export COMPOSER_CARD=admin@softeq-stars
export COMPOSER_NAMESPACES=never
export COMPOSER_AUTHENTICATION=true
export COMPOSER_MULTIUSER=true
export COMPOSER_DATASOURCES='{
 "db": {
   "name": "db",
   "host": "localhost",
   "port": 27017,
   "database": "wallet",
   "user": "walletadmin",
   "password": "password",
   "connector": "mongodb"
 }
}'
export COMPOSER_PROVIDERS='{
 "google": {
   "provider": "google-oauth20",
   "module": "passport-google-oauth20",
   "clientID": "496312603040-r5bkelsij1d2f763iq3bfall3e0bqdi3.apps.googleusercontent.com",
   "clientSecret": "h5-mVDwYVIfpBvog8UikHdMX",
   "authPath": "/auth/google",
   "callbackURL": "/auth/google/callback",
   "successRedirect": "/",
   "failureRedirect": "/",
   "scope": "email"
 }
}'
composer-rest-server -t true

4.3.4 Создание карточки для пользователя
Чтобы добавить нового участника (participant) и создать для него карточку нужно выполнить следующие команды
composer participant add -d '{"$class":"com.softeq.stars.StarManager", "userId":"manager1","firstName":"Vasily","lastName":"Hodin", "email": "vasily.hodin@softeq.com"}' -c admin@softeq-stars

composer identity issue --newUserId manager1 --participantId  com.softeq.stars.StarManager#manager1 --card admin@softeq-stars --file manager1.card
Будет создан файл manager1.card  который теперь можно импортировать через REST API (/wallet)
Чтобы проверить через эксплорер последовательность действий такая:
Переходим на https://localhost:3000/auth/google и производим вход
Будем перенаправлены на https://localhost:3000/explorer 
Скролим вниз до Wallet, раскрываем, выбираем метод POST /wallet/import
Выбираем файл manager1.card в поле card, и в поле namе вводим manager1
Нажимаем Try it out, должен быть код ответа 204
Выбираем например метод GET /StarManager - теперь он должен срабатывать

