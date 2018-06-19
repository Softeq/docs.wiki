# 1. Setup development environment

## 1.1. Tools

### 1.1.1. Setup tools

You need to have all of [this](https://hyperledger.github.io/composer/latest/installing/installing-prereqs.html) in order to continue with tools setup.

Prerequsites:
* __Operating Systems__: Ubuntu Linux 14.04 / 16.04 LTS (both 64-bit), or Mac OS 10.12
* __Docker Engine__: Version 17.03 or higher
* __Docker-Compose__: Version 1.8 or higher
* __Node__: 8.9 or higher (note version 9 is not supported)
* __npm__: v5.x
* __git__: 2.9.x or higher
* __Python__: 2.7.x

Lates doc of how to setup developers tools can be found [here](https://hyperledger.github.io/composer/latest/installing/development-tools)

First, you need to setup CLI (Command line interface) tools:

```shell
npm install -g composer-cli
npm install -g composer-rest-server
npm install -g generator-hyperledger-composer
npm install -g yo
npm install -g composer-playground
```

Then you need to download and setup development environment for Hyperledger Fabric (script will download and set up proper docker containers for Hyperledger Fabric)

```shell
mkdir ~/fabric-tools && cd ~/fabric-tools
curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.tar.gz
tar -xvf fabric-dev-servers.tar.gz
./downloadFabric.sh
```

### 1.1.2. Start/stop fabric

#### 1.1.2.1. Запуск

```shell
cd ~/fabric-tools
./startFabric.sh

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

Sandbox will be available on [http://localhost:8080/login](http://localhost:8080/login)
In order to work with it, you will need admin peer card