### Run Electrum from Source on macOS

1. Prerequisites

       brew tap cuber/homebrew-libsecp256k1
       brew install libsecp256k1
       brew install pyqt5
       brew install protobuf
       brew upgrade protobuf

2. Install

       git clone git://github.com/spesmilo/electrum.git
       cd electrum
       git submodule update --init
       
       # install coinkite colcard protocol for python3
       pip3 install ckcc-protocol

       # install trezor protocol for python3
       pip3 install trezor

       # install project
       pip3 install .
       protoc --proto_path=electrum --python_out=electrum electrum/paymentrequest.proto

3. Run

       # mainnet
       ./run_electrum --oneserver --server 192.168.1.6:50001:t

       # testnet
       ./run_electrum --testnet --oneserver --server 192.168.1.6:50101:t