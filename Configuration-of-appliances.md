# Configuration
The configuration file declaring the client and their respective attributes to be exchanged is located in *~/.knx/bridge/CONFIG.yaml*. Folder and initial configuration template will be created by installation script.

## Structure

 1. **Section - general configuration for KNXBridge service:**
		 General KNXBridge service related configuration like logging level. all configuration values start with *config**.
 2. **Section - appliances/gateway definitions:**
		 List of defined appliance/gateways. Multiple instances of the same appliance/gateway type can be defined and are identified by their unique ID. An appliance is a physical device in the real world either being directly available via a TCP-based network(e.g. ModBus via TCP) or a gateway acting an intermediate translator for the actual devices (e.g. ZigBee gateway).
 3. **Section - physical device and attributes definition:**
		 List of physical devices and attributes which are supposed to be monitored or updated based on either changes in the physical device or the KNX bus.

For reference of all attributes and template of the whole configuration file refer to [template configuration file](https://github.com/MBizm/KNXBridge/blob/main/src/CONFIG.yaml).

## KNXBridge configuration

    configSet:  Optional Title for your configuration file
    configNote: >
      Optional detailed description and remarks for your configuration file
    configVersion:  0.3 		# format version of config file
    configVerbose:  "info"	# log level - "off", "error", "warning", "change", "info" 

## Supported appliances/gateways
| Specification | Querying procedure |  Remark |
|--|--|--|
| ModBus | Polling with frequency defined via *updFreq* attribute | -- |
|ZigBee|Polling via the [deConz ZigBee Gateway Rest API](https://www.dresden-elektronik.de/funk/software/deconz.html) with frequency defined via *updFreq* attribute | -- |
| MQTT | Listening to defined MQTT broker instance with immediate update to the KNX bus. | **Watch out: high frequency update of MQTT clients might flood your KNX bus!!**|
|KNX | KNXDaemon can register as a listener for a KNX address and route the value to another target address. | -- |

### KNXD appliance definition (obligatory):

    knxdAppliance:
    knxdIP:     <ENTER YOUR IP HERE>
  
### ModBus appliance definition (optional):

    modbusAppliance:
      - modbusApplID: 0
        modbusName:   "Solar Inverter"
        modbusIP:     <ENTER YOUR IP HERE>
        modbusPort:   "1502"

### ZigBee gateway definition (optional):

The ZigBee gateway acts as a multiplexer for multiple physical devices. Configuration is therefore two-folded by configuration of gateway and the actual physical zigbee device.

**deConz Gateway configuration:**

    deconzAppliance:
        deConzIP:     <ENTER YOUR IP HERE>
        deConzPort:   <ENTER YOUR PORT HERE>
        deConzToken:  <ENTER YOUR AUTH TOKEN HERE>

**ZigBee appliance configuration:**

    zigbeeAppliance:
      - zigbeeApplID: 	1001a
        zigbeeName:   	"Smart Things Garage Gate - Closing State"
        deConzID:     	2
        deConzType:   	"sensors"

### MQTT broker definition (optional):

    mqttAppliance:
      - mqttApplID:   100
        mqttName:     "MQTT Broker Instance"
        mqttIP:       <ENTER YOUR IP HERE>
    	mqttPort:     "1883"
    	mqttUser:     "myUser"
    	mqttPasswd:   "myPasswd"