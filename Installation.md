### 环境安装

### 
以太坊现在有三种实现 C++, Python, GO

#### 安装Geth
https://geth.ethereum.org/install/

Go version > 1.8

>安装说明
http://docs.studygolang.com/doc/install

```
curl -O  https://studygolang.com/dl/golang/go1.10.linux-amd64.tar.gz

tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
```

```
git clone https://github.com/ethereum/go-ethereum
sudo apt-get install -y build-essential golang
cd go-ethereum
make geth
geth -h
```

### Solidity
http://solidity.readthedocs.io/en/v0.4.20/









#### Install Geth
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum

sudo apt-get update
sudo apt-get install ethereum-unstable


#### Install CPP-ETHEREUM

```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install cpp-ethereum
```

Develop Edition
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install cpp-ethereum


### 配置私链节点
创建genesis.json文件
创建data文件夹

### 初始化

geth --datadir data init genesis.json


### 启动节点
geth --datadir data --networkid 123456 --rpc --rpccorsdomain "*" --nodiscover console




















### 虚拟化
Run inside docker container

If you prefer containerized processes, you can run go-ethereum as a docker container too. We currently maintain four different docker images for running the latest stable or develop versions of Geth.

    ethereum/client-go:latest is the latest develop version of Geth
    ethereum/client-go:stable is the latest stable version of Geth
    ethereum/client-go:{version} is the stable version of Geth at a specific version number
    ethereum/client-go:release-{version} is the latest stable version of Geth at a specific version family

We also maintain four different docker images for running the latest stable or develop versions of miscellaneous Ethereum tools.

    ethereum/client-go:alltools-latest is the latest develop version of the Ethereum tools
    ethereum/client-go:alltools-stable is the latest stable version of the Ethereum tools
    ethereum/client-go:alltools-{version} is the stable version of the Ethereum tools at a specific version number
    ethereum/client-go:alltools-release-{version} is the latest stable version of the Ethereum tools at a specific version family

The image has the following ports automatically exposed:

    8545 TCP, used by the HTTP based JSON RPC API
    8546 TCP, used by the WebSocket based JSON RPC API
    30303 TCP and UDP, used by the P2P protocol running the network
    30304 UDP, used by the P2P protocol's new peer discovery overlay

Note, if you are running an Ethereum client inside a docker container, you might want to mount in a data volume as the client's data directory (located at /root/.ethereum inside the container) to ensure that downloaded data is preserved between restarts and/or container life-cycles.


```
docker run -d --name ethereum-node -v /home/felmoon/ethereum:/root \
           -p 8545:8545 -p 30303:30303 \
           ethereum/client-go
```
