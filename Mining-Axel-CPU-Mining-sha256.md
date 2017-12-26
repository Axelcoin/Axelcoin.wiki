# install dependencies
sudo apt-get install libcurl4-openssl-dev libncurses5-dev pkg-config automake yasm

# clone cpuminer
git clone https://github.com/pooler/cpuminer.git

# compile
cd cpuminer


./autogen.sh

./configure CFLAGS="-O3"

make

# choose a miner pool and register there

# start the miner
./minerd -a sha256d --url=stratum+tcp://51.254.117.182:3032 --user=axelcoinaddress --pass=x