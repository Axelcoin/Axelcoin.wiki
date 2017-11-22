apt-get update;


apt-get upgrade 

apt-get dist-upgrade,

apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev

apt-get install libboost-all-dev git mc htop npm nodejs nodejs-legacy libminiupnpc-dev 

apt-get install libevent-dev


add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update$ sudo apt-get install libdb4.8-dev libdb4.8++-dev


git clone https://github.com/Axelcoin/Axelcoin

cd Axelcoin
cd src
cd leveldb
chmod a+x build_detect_platformcd 

cd ..
make -f makefile.unix
mv Axelcoin.conf /root/.Axelcoin
start Axelcoin
./Axelcoind

