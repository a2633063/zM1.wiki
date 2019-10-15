以下配置支持zM1固件v0.0.3及以上版本

zM1支持接入home assistant(以下简称为ha).

## zM1设置

zM1通过MQTT服务器接入ha.通过[MQTT配置](https://github.com/a2633063/zM1/wiki/开始使用#MQTT配置)使zM1接入ha连接的MQTT服务器.即可

注意:必须能够用app通过mqtt进行控制,之后的homeassistant接入才能成功,如果app无法通过mqtt控制,请先完成固件及hass的mqtt的相关配置.



## home assistant设置

本文为固件文档,homeassistant的相关教程请自行查阅.

以下内容中,请将`MACMAC`替换为你的排插的mac地址,不带冒号,全部小写,如`123456789abc`

(mac地址可以在app设备设置页面中点击mac地址直接复制)

>  注意:如果接入多个zM1,请保证以下 `name`字段唯一性

```
sensor:
  - platform: mqtt
    name: 'zm1_MACMAC_temperature'
    # friendly_name: 温度
    state_topic: 'device/zm1/MACMAC/sensor'
    unit_of_measurement: '°C'
    icon: 'mdi:thermometer'
    value_template: '{{ value_json.temperature }}'
    availability_topic: "device/zm1/MACMAC/availability"
    payload_available: 1
    payload_not_available: 0
  - platform: mqtt
    name: 'zm1_MACMAC_humidity'
    # friendly_name: 湿度
    state_topic: 'device/zm1/MACMAC/sensor'
    unit_of_measurement: '%'
    icon: mdi:water-percent
    value_template: '{{ value_json.humidity }}'
    availability_topic: "device/zm1/MACMAC/availability"
    payload_available: 1
    payload_not_available: 0
  - platform: mqtt
    name: 'zm1_MACMAC_pm25'
    availability_topic: "device/zm1/MACMAC/availability"
    payload_available: 1
    payload_not_available: 0
    # friendly_name: PM25
    state_topic: 'device/zm1/MACMAC/sensor'
    unit_of_measurement: 'μg/m³'
    icon: mdi:blur
    value_template: '{{ value_json.PM25 }}'
  - platform: mqtt
    name: 'zm1_MACMAC_hcho'
    # friendly_name: 甲醛
    state_topic: 'device/zm1/MACMAC/sensor'
    unit_of_measurement: 'mg/m³'
    icon: mdi:chemical-weapon
    value_template: '{{ value_json.formaldehyde }}'
    availability_topic: "device/zm1/MACMAC/availability"
    payload_available: 1
    payload_not_available: 0

input_number:
  zm1_brightness_MACMAC:
    name: zm1亮度_MACMAC
    initial: 4
    min: 0
    max: 4
    step: 1
    icon: mdi:weather-windy
    availability_topic: "device/zm1/MACMAC/availability"
    payload_available: 1
    payload_not_available: 0

automation:
#获取zM1亮度
  - alias: get_zm1_brightness_MACMAC
    trigger:
      platform: mqtt
      topic: 'device/zm1/MACMAC/state'
    action:
      - service: homeassistant.turn_off
        data:
          entity_id: automation.set_zm1_brightness_MACMAC
      - service: input_number.set_value
        data_template:
          entity_id: input_number.zm1_brightness_MACMAC
          value: "{{ trigger.payload_json.brightness }}"
#设置zM1亮度
  - alias: set_zm1_brightness_MACMAC
    trigger:
      platform: state
      entity_id: input_number.zm1_brightness_MACMAC
    action:
      - service: homeassistant.turn_on
        data:
          entity_id: automation.set_zm1_brightness_MACMAC
      - service: mqtt.publish
        data_template:
          topic: 'device/zm1/MACMAC/set'
          retain: false
          payload: "{\"mac\":\"MACMAC\",\"brightness\":{{ states('input_number.zm1_brightness_MACMAC') | int }}}"
#设置zM1发送亮度自动化延时打开
  - alias: open_set_zm1_brightness_MACMAC_delay
    trigger:
      platform: mqtt
      topic: 'device/zm1/MACMAC/state'
    action:
      - delay: 00:00:00.20
      - service: homeassistant.turn_on
        data:
          entity_id: automation.set_zm1_brightness_MACMAC


homeassistant:
  customize:
    sensor.zm1_MACMAC_temperature:
      friendly_name: zM1温度
    sensor.zm1_MACMAC_humidity:
      friendly_name: zM1湿度
    sensor.zm1_MACMAC_pm25:
      friendly_name: zM1 PM2.5
    sensor.zm1_MACMAC_hcho:
      friendly_name: zM1甲醛
```

