```
<Device Type="Bluetooth"
        Address=<str>
        >
  <Command Name=<string>
           Data=<string>
           />
  ...
</Device>
```

***

### Device ###
- **Type** "Bluetooth"
- **Address** MAC-Adresse eines Gerätes

***

### Command ###
Ein **Device** kann beliebig viele **Command** Unterpunkte besitzen.

- **Name** Angezeigter Name des Befehls
- **Data** Zeichenfolge die an die Maschine gesendet wird