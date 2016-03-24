```
<Device Type="TCP"
        Server=<str>
        Port=<int>
        >
  <Command Name=<string>
           Data=<string>
           >
  </Command>
  ...
</Device>
```

***

### Device ###
- **Type** "TCP"
- **Server** Server IP oder URL
- **Port** Portnummer

***

### Command ###
Ein **Device** kann beliebig viele **Command** Unterpunkte besitzen.

- **Name** Angezeigter Name des Befehls
- **Data** Zeichenfolge die an die Maschine gesendet wird