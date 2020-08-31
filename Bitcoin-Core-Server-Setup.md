## Bitcoin Core Server Setup

### OS: Ubuntu 20.04
### Bitcoin Version: 0.20.1

    apt update
    apt upgrade


Mount a data drive?

    # list disks
    sudo lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL

    # if you need to partition disk:
    mkfs -t ext4 /dev/sdx

    # make dir for disk to mount to
    mkdir -p /mnt/diskx

    # mount it
    mount /dev/sdx /mnt/diskx

Install tor proxy ([source for installation instructions](https://itrendbuzz.com/install-tor-proxy-on-ubuntu/)). Bitcoin Core [tor docs](https://github.com/bitcoin/bitcoin/blob/master/doc/tor.md)

    echo deb https://deb.torproject.org/torproject.org bionic main > /etc/apt/sources.list
    echo deb-src https://deb.torproject.org/torproject.org bionic main >> /etc/apt/sources.list.d/tor.list
    
    curl https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --import
    
    gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | apt-key add -
    
    sudo apt install tor
    sudo apt install tor deb.torproject.org-keyring nyx
    # Note: nyx is a tor monitoring utility
    
    which tor
    # /usr/sbin/tor
    
    tor --version
    # Tor version 0.4.1.5.
    
    /etc/init.d/tor start
    # Tor proxy starts on 9050

Not shown here but may be desired: [set tor admin password](https://www.linux.com/tutorials/beginners-guide-tor-ubuntu/)

Open `/etc/fstab` and add the line `/dev/nbd1 /mnt/data auto  defaults,nofail,errors=remount-ro 0 2`

    adduser bitcoin
    cd /home/bitcoin
    wget https://bitcoin.org/bin/bitcoin-core-0.19.0.1/bitcoin-0.19.0.1-x86_64-linux-gnu.tar.gz
    tar xzfv bitcoin-0.19.0.1-x86_64-linux-gnu.tar.gz
    rm ./*.gz
    chown -R bitcoin:bitcoin /home/bitcoin/bitcoin-0.19.0.1/
    wget https://raw.githubusercontent.com/bitcoin/bitcoin/master/contrib/init/bitcoind.service
    mv bitcoind.service /etc/systemd/system/bitcoind.service
    mkdir /etc/bitcoin
    wget https://raw.githubusercontent.com/janoside/bitcoin-resources/master/files/bitcoin.conf
    mv bitcoin.conf /etc/bitcoin/

Edit config as needed

    vim /etc/bitcoin/bitcoin.conf

Permissions

    chown -R bitcoin:bitcoin /etc/bitcoin
    ln -s /home/bitcoin/bitcoin-0.19.0.1/bin/bitcoind /usr/bin/
    mkdir /mnt/data/bitcoin
    chown -R bitcoin:bitcoin /mnt/data/bitcoin

Start up

    systemctl daemon-reload
    systemctl enable bitcoind.service
    systemctl start bitcoind.service
