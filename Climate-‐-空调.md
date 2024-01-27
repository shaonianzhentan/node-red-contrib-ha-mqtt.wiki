
![image](https://github.com/shaonianzhentan/node-red-contrib-ha-mqtt/assets/5294022/a417d813-dd7a-4647-8982-88c2adacdcd3)
![image](https://github.com/shaonianzhentan/node-red-contrib-ha-mqtt/assets/5294022/df132690-e686-4101-a4ea-41ecf9b6dd65)

```json
[
    {
        "id": "2bb90ec3dcadb206",
        "type": "tab",
        "label": "Climate",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "5e0917ca14cdd5d0",
        "type": "ha-mqtt-climate",
        "z": "2bb90ec3dcadb206",
        "server": "8672849eb803c6e3",
        "device": "02c940ba547f5196",
        "name": "空调",
        "config": "",
        "x": 490,
        "y": 180,
        "wires": [
            [
                "b8f33c1acc96972e"
            ],
            [
                "b8f33c1acc96972e"
            ],
            [
                "b8f33c1acc96972e"
            ],
            [
                "b8f33c1acc96972e"
            ],
            [
                "b8f33c1acc96972e"
            ]
        ]
    },
    {
        "id": "b8f33c1acc96972e",
        "type": "debug",
        "z": "2bb90ec3dcadb206",
        "name": "debug 2",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "statusVal": "",
        "statusType": "auto",
        "x": 780,
        "y": 180,
        "wires": []
    },
    {
        "id": "bef2aaa9fb838fe3",
        "type": "inject",
        "z": "2bb90ec3dcadb206",
        "name": "Input",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "attributes",
                "v": "{ \"key\": \"value\" }",
                "vt": "json"
            },
            {
                "p": "mode",
                "v": "auto",
                "vt": "str"
            },
            {
                "p": "temperature",
                "v": "18",
                "vt": "str"
            },
            {
                "p": "current_humidity",
                "v": "20",
                "vt": "num"
            },
            {
                "p": "target_humidity",
                "v": "30",
                "vt": "str"
            },
            {
                "p": "swing_mode",
                "v": "on",
                "vt": "str"
            },
            {
                "p": "fan_mode",
                "v": "auto",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "25.5",
        "payloadType": "num",
        "x": 230,
        "y": 180,
        "wires": [
            [
                "5e0917ca14cdd5d0"
            ]
        ]
    },
    {
        "id": "8672849eb803c6e3",
        "type": "mqtt-broker",
        "name": "",
        "broker": "localhost",
        "port": "1883",
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "4",
        "keepalive": "60",
        "cleansession": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "willMsg": {},
        "sessionExpiry": ""
    },
    {
        "id": "02c940ba547f5196",
        "type": "ha-mqtt-device",
        "name": "测试设备",
        "config": ""
    }
]
```