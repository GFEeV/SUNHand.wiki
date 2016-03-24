```
<Device Type="Serial"
        Port=<str>
        Baudrate=<int>
        FlowControl=(None|Hardware|Software|Unknown)
        Parity=(None|Even|Odd|Mark|Space)
        StopBits=(1|1.5|2)
        DataBits=(5|6|7|8)
        Terminate=<string>
        Advance=True
        >
  <Command Name=<string>
           Data=<string>
           Structure=<string>
           >
    <Parameter Name=<string>
               Type=<string>
               Default=<string>
               />
    ...
  </Command>
  ...
</Device>
```

***

### Device ###
- **Type** "Serial"
- **Port** Standard Port für das Device
- **Baudrate** Standard Baudrate für das Device
- **FlowControl** Einer von folgenden Werten:
  - None
  - Hardware
  - Software
  - Unknown
- **Parity** Einer von folgenden Werten:
  - None
  - Even
  - Odd
  - Mark
  - Space
- **StopBits** Einer von folgenden Werten:
  - 1
  - 1.5
  - 2
- **DataBits** Einer von folgenden Werten:
  - 5
  - 6
  - 7
  - 8
- **Terminate** Terminierungsstring einer Nachricht. Z.B. "\r\n"
- **Advance** _True_ wenn der Advancemode als Standard aktiviert sein soll

***

### Command ###
Ein **Device** kann beliebig viele **Command** Unterpunkte besitzen.

- **Name** Angezeigter Name des Befehls
- **Data** Zeichenfolge die an die Maschine gesendet wird
- **Structure** Struktur für Parameter. Hierbei werden folgende Werte ersetzt:
  - **C** Der Befehl selbst
  - **PX** der **X**'te Parameter. **X** ist eine positive Zahl.

***

### Parameter ###
Ein **Command** kann beliebig viele **Parameter** Unterpunkte besitzen.

- **Name** Parametername
- **Type** Paremetertyp
- **Default** Standardwert