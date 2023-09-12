```json
[
    {
        "id": "d4d555b1b09086d2",
        "type": "tab",
        "label": "Device Tracker",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "675fdde55d350f6f",
        "type": "ha-mqtt-device_tracker",
        "z": "d4d555b1b09086d2",
        "server": "2a52200708303a64",
        "device": "42d6f2a7a999a723",
        "name": "GPS定位",
        "config": "{\"source_type\":\"gps\"}",
        "x": 440,
        "y": 200,
        "wires": []
    },
    {
        "id": "78388587dcc9a3c2",
        "type": "inject",
        "z": "d4d555b1b09086d2",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "attributes",
                "v": "{ \"key\": \"value\" }",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "home",
        "payloadType": "str",
        "x": 190,
        "y": 60,
        "wires": [
            [
                "3a650feaa565b0ff"
            ]
        ]
    },
    {
        "id": "c8b3033f2fae50f1",
        "type": "inject",
        "z": "d4d555b1b09086d2",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "attributes",
                "v": "{ \"key\": \"test\" }",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "not_home",
        "payloadType": "str",
        "x": 200,
        "y": 120,
        "wires": [
            [
                "3a650feaa565b0ff"
            ]
        ]
    },
    {
        "id": "3a650feaa565b0ff",
        "type": "ha-mqtt-device_tracker",
        "z": "d4d555b1b09086d2",
        "server": "2a52200708303a64",
        "device": "42d6f2a7a999a723",
        "name": "My Home",
        "config": "",
        "x": 440,
        "y": 80,
        "wires": []
    },
    {
        "id": "16093b41d5bb499c",
        "type": "inject",
        "z": "d4d555b1b09086d2",
        "name": "",
        "props": [
            {
                "p": "attributes",
                "v": "{\"longitude\":113.45491,\"latitude\":30.356467}",
                "vt": "json"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "x": 190,
        "y": 200,
        "wires": [
            [
                "675fdde55d350f6f"
            ]
        ]
    },
    {
        "id": "bfb09b24cd85a2f3",
        "type": "ha-mqtt-device_tracker",
        "z": "d4d555b1b09086d2",
        "server": "2a52200708303a64",
        "device": "42d6f2a7a999a723",
        "name": "BD09转GPS",
        "config": "{\"source_type\":\"gps\"}",
        "x": 450,
        "y": 280,
        "wires": []
    },
    {
        "id": "0edd6781ab03382a",
        "type": "ha-mqtt-device_tracker",
        "z": "d4d555b1b09086d2",
        "server": "2a52200708303a64",
        "device": "42d6f2a7a999a723",
        "name": "GCJ02转GPS",
        "config": "{\"source_type\":\"gps\"}",
        "x": 460,
        "y": 360,
        "wires": []
    },
    {
        "id": "43103d47f9c6d249",
        "type": "inject",
        "z": "d4d555b1b09086d2",
        "name": "",
        "props": [
            {
                "p": "attributes",
                "v": "{\"longitude\":113.45491,\"latitude\":30.356467,\"gcoord\":\"BD09\"}",
                "vt": "json"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "x": 190,
        "y": 280,
        "wires": [
            [
                "bfb09b24cd85a2f3"
            ]
        ]
    },
    {
        "id": "d7d2daa43a8b2493",
        "type": "inject",
        "z": "d4d555b1b09086d2",
        "name": "",
        "props": [
            {
                "p": "attributes",
                "v": "{\"longitude\":113.45491,\"latitude\":30.356467,\"gcoord\":\"GCJ02\"}",
                "vt": "json"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "x": 190,
        "y": 360,
        "wires": [
            [
                "0edd6781ab03382a"
            ]
        ]
    },
    {
        "id": "2a52200708303a64",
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
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "42d6f2a7a999a723",
        "type": "ha-mqtt-device",
        "name": "测试设备",
        "config": ""
    }
]
```