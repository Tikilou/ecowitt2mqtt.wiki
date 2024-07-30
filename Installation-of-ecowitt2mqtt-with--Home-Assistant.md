My environment is proxmox V8 (debian bookworm) on Intel N100 CPU with 32Gb of ram, and Waldbelk Halley Weather Station "WH2650A-WIFI3F72" and V1.7.7 firmware. (And it's with metric system with °c and meter, not °f or inch)

-1 : Install Ubuntu core 22.04 on LXC container or real server (256 Mo of ram is enough, it could even start on raspberry Pi Zero or Raspberry PI 1)

-2 : Update OS and install dependencies :  

```
apt update && apt upgrade && apt install nano git python3 python3-pip
```

-3 : Clone repository : 

```
git clone https://github.com/bachya/ecowitt2mqtt.git
```

-4.1 : go to folder and install : 

```
cd ecowitt2mqtt/ && pip3 install.
```
-4.2 : with WSWIEW APP on Android, setting customized ecowitt upload server and give ip adress and 8080 port of your server, path should be set to /data/report.

![](https://i.ibb.co/f8tT6xN/Screenshot-20240730-232812-WSView-Plus.png)

-5 : edit file of service for autostarting ecowitt2mqtt : 

```
nano /etc/systemd/system/ecowitt2mqtt.service (replace IP of mqtt broker by your own mqtt-broker ip) : 
```

```
[Unit]
Description=Ecowitt to MQTT Service
After=network.target

[Service]
ExecStart=/usr/local/bin/ecowitt2mqtt --mqtt-broker=192.168.1.1 --mqtt-topic=ecowitt2mqtt/device_1 --output-unit-temperature=°C --output-unit-speed=m/s --output-unit-distance=km --output-unit-pressure=hPa --output-unit-precipitation-rate=mm/h --output-unit-accumulated-precipitation=mm --output-unit-illuminance=W/m²
Restart=always
User=root
Group=root

[Install]
WantedBy=multi-user.target
```


-6 : enable service and daemon and show if it's running fine : systemctl daemon-reload && systemctl enable ecowitt2mqtt.service && systemctl start ecowitt2mqtt.service && journalctl -xf

-7 : add sensors on home assistant (addon Terminal SSH [enable advanced settings in profile before] and addon mqtt needed !), edit config/configuration.yaml of home assistant with this configuration : 

```
nano config/configuration.yaml
```

```
# Loads default set of integrations. Do not remove.
default_config:

# Load frontend themes from the themes folder
frontend:
  themes: !include_dir_merge_named themes

automation: !include automations.yaml
script: !include scripts.yaml
scene: !include scenes.yaml

# ecowitt2mqtt

mqtt:
  sensor:
    - name: "Ecowitt Indoor Temperature"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.tempin | round (2) }}"

    - name: "Ecowitt Indoor Humidity"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "%"
      value_template: "{{ value_json.humidityin | round (2) }}"

    - name: "Ecowitt Relative Pressure"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "hPa"
      value_template: "{{ value_json.baromrel | round (2) }}"

    - name: "Ecowitt Absolute Pressure"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "hPa"
      value_template: "{{ value_json.baromabs | round (2) }}"

    - name: "Ecowitt Outdoor Temperature"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.temp | round (2) }}"

    - name: "Ecowitt Outdoor Humidity"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "%"
      value_template: "{{ value_json.humidity | round (2) }}"

    - name: "Ecowitt Wind Direction"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°"
      value_template: "{{ value_json.winddir }}"

    - name: "Ecowitt Wind Speed"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "m/s"
      value_template: "{{ value_json.windspeed | round (2) }}"

    - name: "Ecowitt Wind Gust"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "m/s"
      value_template: "{{ value_json.windgust | round (2) }}"

    - name: "Ecowitt Max Daily Gust"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "m/s"
      value_template: "{{ value_json.maxdailygust | round (2) }}"

    - name: "Ecowitt Solar Radiation"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "W/m²"
      value_template: "{{ value_json.solarradiation | round (2) }}"

    - name: "Ecowitt UV Index"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.uv }}"

    - name: "Ecowitt Rain Rate"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm/h"
      value_template: "{{ value_json.rainrate | round (2) }}"

    - name: "Ecowitt Event Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.eventrain | round (2) }}"

    - name: "Ecowitt Hourly Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.hourlyrain | round (2) }}"

    - name: "Ecowitt Daily Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.dailyrain | round (2) }}"

    - name: "Ecowitt Weekly Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.weeklyrain | round (2) }}"

    - name: "Ecowitt Monthly Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.monthlyrain | round (2) }}"

    - name: "Ecowitt Yearly Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.yearlyrain | round (2) }}"

    - name: "Ecowitt Total Rain"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "mm"
      value_template: "{{ value_json.totalrain | round (2) }}"

    - name: "Ecowitt WH65 Battery"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.wh65batt }}"

    - name: "Ecowitt WH25 Battery"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.wh25batt }}"

    - name: "Ecowitt Beaufort Scale"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.beaufortscale }}"

    - name: "Ecowitt Dew Point"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.dewpoint | round (2) }}"

    - name: "Ecowitt Feels Like"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.feelslike | round (2) }}"

    - name: "Ecowitt Frost Point"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.frostpoint | round (2) }}"

    - name: "Ecowitt Frost Risk"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.frostrisk }}"

    - name: "Ecowitt Heat Index"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.heatindex }}"

    - name: "Ecowitt Humidex"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.humidex }}"

    - name: "Ecowitt Humidex Perception"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.humidex_perception }}"

    - name: "Ecowitt Absolute Humidity"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "g/m³"
      value_template: "{{ value_json.humidityabs | round (2) }}"

    - name: "Ecowitt Indoor Absolute Humidity"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "g/m³"
      value_template: "{{ value_json.humidityabsin | round (2) }}"

    - name: "Ecowitt Relative Strain Index"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.relative_strain_index }}"

    - name: "Ecowitt Relative Strain Index Perception"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.relative_strain_index_perception }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 1"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_1 }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 2"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_2 }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 3"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_3 }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 4"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_4 }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 5"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_5 }}"

    - name: "Ecowitt Safe Exposure Time Skin Type 6"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "minutes"
      value_template: "{{ value_json.safe_exposure_time_skin_type_6 }}"

    - name: "Ecowitt Simmer Index"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "°C"
      value_template: "{{ value_json.simmerindex }}"

    - name: "Ecowitt Simmer Zone"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.simmerzone }}"

    - name: "Ecowitt Perceived Solar Radiation"
      state_topic: "ecowitt2mqtt/device_1"
      unit_of_measurement: "W/m²"
      value_template: "{{ value_json.solarradiation_perceived | round (2) }}"

    - name: "Ecowitt Thermal Perception"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.thermalperception }}"

    - name: "Ecowitt Wind Chill"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.windchill }}"

    - name: "Ecowitt Wind Direction Name"
      state_topic: "ecowitt2mqtt/device_1"
      value_template: "{{ value_json.winddir_name }}"
```

-8 : restart home assistant

-9 : It's possible to make a new card in Home of Home assistant, with this Yaml configuration : 

```
type: entities
entities:
  - entity: sensor.ecowitt_outdoor_temperature
    name: Température extérieure
    icon: mdi:thermometer
  - entity: sensor.ecowitt_outdoor_humidity
    name: Taux d'humidité
    icon: mdi:water-percent
  - entity: sensor.ecowitt_indoor_temperature
    name: Température des graines/greffons
    icon: mdi:thermometer
  - entity: sensor.ecowitt_wind_speed
    name: Vitesse du vent
    icon: mdi:weather-windy
  - entity: sensor.ecowitt_solar_radiation
    name: Énergie solaire/m2
    icon: mdi:weather-sunny
  - entity: sensor.ecowitt_uv_index
    name: Niveau des ultraviolets
    icon: mdi:sunglasses
  - entity: sensor.ecowitt_rain_rate
    name: Épisode de pluie
    icon: mdi:water
  - entity: sensor.ecowitt_absolute_pressure
    icon: mdi:gauge
    name: Pression absolue
  - entity: sensor.ecowitt_dew_point
    icon: mdi:home-thermometer
    name: Point de rosée
  - entity: sensor.ecowitt_wind_direction_name
    icon: mdi:compass
    name: Direction du vent
title: Waldbeck Halley (Pépinière)
state_color: true
```

10 : that's it, you can now use any Ecowitt-compatible station with unlimited Home assistant machines or any device compatible with MQTT. :100: 


![](https://i.ibb.co/p3WQ6FT/Capture-d-cran-du-2024-07-30-23-33-05.png)


Tutorial by [PEPINATURE, la pépinière écologique et nourricière (France)](https://pepinature.com).

![](https://pepinature.com/modules/ps_banner/img/0f073ff5aa4e0c6984a3db0ee759ab5e.png)
