### Setup and run ElectrumX Server

1. Install

       pip3 install plyvel
       git clone https://github.com/kyuupichan/electrumx.git
       cd electrumx
       pip3 install .
       cp contrib/systemd/electrumx.service /etc/systemd/system/
       mkdir /path/for/electrumx-data-dir

2. Edit `electrumx.service`

       ...
       ExecStart=/path/to/electrumx/git/electrumx_server
       User=yourusername
       ...

3. Generate self-signed certificate (so Electrum wallet can connect over TLS):

       cd /path/for/electrumx-data-dir
       openssl genrsa -out server.key 2048
       openssl req -new -key server.key -out server.csr
       # leave everything blank if desired
       openssl x509 -req -days 1825 -in server.csr -signkey server.key -out server.crt
        
4. Create config file `/etc/electrumx.conf`. Populate with [environment variables](https://electrumx.readthedocs.io/en/latest/environment.html):

       COIN=BitcoinSegwit
       DB_DIRECTORY=/path/to/data-dir/
       DAEMON_URL=bitcoin-rpc-username:bitcoin-rpc-password@127.0.0.1
       TOR_PROXY_HOST=127.0.0.1
       PEER_DISCOVERY=self
       PEER_ANNOUNCE=
       SERVICES=tcp://:50001,ssl://:50002
       SSL_CERTFILE=/path/for/electrumx-data-dir/server.crt
       SSL_KEYFILE=/path/for/electrumx-data-dir/server.key
        
5. Start and monitor

       systemctl daemon-reload
       systemctl enable electrumx.service   # start at boot
       service electrumx start
       journalctl -u electrumx -f