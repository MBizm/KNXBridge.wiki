# KNXBridge
Declarative EIB/KNX client for ease of bridging between KNX and other home automation specifications. Declaration is done via simple YAML file. The KNX Bridge client running as a daemon, assuring data transfer (r/w) and data transformation without the need for one line of code.

## Prerequisites:
 - Running [KNXD daemon](https://github.com/smurfix/knxd) for communication with the KNX bus
 - The [EIB/KNX Client](https://github.com/MBizm/KNXPClient) as the Python-interface with KNXD
 - The [Python3-ified version of pKNyX](https://github.com/MBizm/KNXPDPT) for transformation of KNX Datapoint Types (DPT) 
