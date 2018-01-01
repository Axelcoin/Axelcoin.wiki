Welcome to the Axelcoin wiki!


How to compile the linux QT wallet

if you are root user just copy paste apt-get install git qt5-default qt5-qmake qtbase5-dev-tools qttools5-dev-tools build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-thread-dev libssl-dev libdb++-dev libminiupnpc-dev libqrencode-dev

if you are a non root user put sudo in front of all commands here.

On your home directory.

git clone https://github.com/Axelcoin/Axelcoin

cd Axelcoin

qmake Axelcoin-qt.pro

make


the Output will be a Axelcoin-qt wallet app to run