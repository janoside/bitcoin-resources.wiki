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
       pip3 install ckcc-protocol # coldcard plugin
       pip3 install trezor # trezor plugin
       pip3 install .
       protoc --proto_path=electrum --python_out=electrum electrum/paymentrequest.proto
