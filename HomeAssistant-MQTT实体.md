在NodeRED里生成HomeAssistant实体设备

> HomeAssistant启动时会自动配置设备
```yaml
service: mqtt.publish
data:
  topic: homeassistant/status
  payload: online
```

## alarm_control_panel- 警报面板
```json
{

}
```

## binary_sensor- 二进制传感器
```json
{

}
```

## button- 按钮
```json
{

}
```

## camera- 摄像头
```json
{

}
```

## climate- 空调
```json
{

}
```

## cover- 窗帘
```json
{

}
```

## device_tracker- 设备检测
```json
{

}
```

## device_trigger - 设备触发器
```json
{

}
```
## fan - 风扇
```json
{

}
```
## humidifier - 加湿器
```json
{

}
```
## light - 灯
```json
{
    "effect_list": [ "模式一", "模式二" ]
}
```

## lock - 锁
```json
{

}
```
## number - 数字
```json
{

}
```
## scene - 场景
```json
{

}
```

## select - 选择器
```json
{

}
```
## sensor - 传感器
```json
{

}
```

## switch- 开关
```json
{
    "effect_list": [ "模式一", "模式二" ]
}
```
## tag - 标签
```json
{

}
```
## vacuum - 扫地机器人
```json
{

}
```
