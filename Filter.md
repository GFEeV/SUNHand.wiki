**Ein Filter sollte immer über die Grafische Oberfläche erstellt werden.**
```
<Filter Name=<string>
        Linebreak=(True|False)
        Active=(True|False)
        Overwrite=(True|False)
        Format=<string>
        Output=<string>
        Header=<string>
        >
    <Trigger Target=<string>
             Pattern=<string>
             />
    <Preprocess Action=(Unhexlify|Encode|Decode|JSON)
                Parameter=<string>
                />
</Filter>
```

***

### Filter ###
- **Name** Filtername
- **Linebreak** Einer von folgenden Werten:
  - True
  - False
- **Active** Einer von folgenden Werten:
  - True
  - False
- **Overwrite** Einer von folgenden Werten:
  - True
  - False
- **Format** Formatstring
- **Output** Export Dateiname
- **Header** Exportdatei Kopfzeile

***

### Trigger ###
Ein **Filter** kann beliebig viele **Trigger** Unterpunkte besitzen.

- **Target** Einer oder durch Komma getrennte folgende Werte:
  - sender
  - receiver
  - message
- **Pattern** Suchbegriff (auch regex)

***

### Preprocess ###
Ein **Filter** kann beliebig viele **Preprocess** Unterpunkte besitzen.

- **Action** Einer von folgenden Werten:
  - Unhexlify
  - Encode
  - Decode
  - JSON
- **Parameter**
  - Unhexlify
    - Parameter wird nicht verwendet
  - Encode
    - Parameter wird nicht verwendet
  - Decode
    - Parameter wird nicht verwendet
  - JSON
    - Formatangabe wobei **{\<Variable\>}** durch die **\<Variable\>** im JSON ersetzt wird.