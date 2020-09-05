# BTCPayServer Setup

Running on Ubuntu

1. Install .NET

        wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb
        sudo dpkg -i packages-microsoft-prod.deb
        sudo apt-get install apt-transport-https
        sudo apt-get update
        sudo apt-get install -y dotnet-sdk-3.1

2. Install and run NBXplorer

        git clone https://github.com/dgarage/NBXplorer
        cd NBXplorer
        ./build.sh
        nohup ./run.sh > out.log &

3. Install and run BTCPayServer

        git clone https://github.com/btcpayserver/btcpayserver
        cd btcpayserver
        ./build.sh
        nohup ./run.sh --port 8080 --bind 0.0.0.0 > out.log &

4. Install LetsEncrypt cert:

       wget https://github.com/janoside/bitcoin-resources/blob/master/files/btcpay-nginx-config.txt
       mv btcpay-nginx-config.txt /etc/nginx/sites-available/btcpay.btc21.org
       cd /etc/nginx/sites-enabled/
       ln -s ../sites-available/btcpay.btc21.org .
       service nginx restart
       certbot --nginx -d btcpay.btc21.org
       service nginx restart


Optional:

    vim /etc/systemd/system/nbexplorer.service
    sudo systemctl enable nbxplorer.service
    sudo service nbxplorer start
    sudo service nbxplorer status

    vim /etc/systemd/system/btcpayserver.service
    sudo systemctl enable btcpayserver.service
    sudo service btcpayserver start
    sudo service btcpayserver status
