Welcome to the tasmota-template wiki!

# List of devices
## XS-SSA01
* Ali-Express
```
{"NAME":"XS-SSA01-Ali01","GPIO":[255,255,255,255,255,255,0,0,56,17,255,21,255],"FLAG":0,"BASE":18}
```

```
{"NAME":"XS-SSA01-Ali02","GPIO":[255,17,255,255,255,255,0,0,255,53,21,255,255],"FLAG":0,"BASE":18}
```

## XS-SSA05
* Ali-Express
```
{"NAME":"XS-SSA05-Ali01","GPIO":[57,255,255,131,255,133,0,0,21,17,255,255,255],"FLAG":1,"BASE":18}
```

## Choifoo
* Ali-Express
```
{"NAME":"Choifoo-Socket","GPIO":[0,0,0,0,157,0,0,0,21,0,0,0,0],"FLAG":0,"BASE":18}
```

# Notes
[Configuring unknown devices](https://tasmota.github.io/docs/Configuration-Procedure-for-New-Devices/)
* MQTT : don't forget to announce new device added
```
SetOption19 1
```