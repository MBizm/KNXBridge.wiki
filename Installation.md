## Installation

    git clone https://github.com/MBizm/KNXBridge
    cd src
    ./register_daemon.sh

KNX Bridge will be executed as a daemon service. Configuration will be taken from *~/.knx/bridge/CONFIG.yaml*.
The daemon needs to be restarted everytime the configuration changes via *sudo systemctl restart KNXBridgeDaemon*.
