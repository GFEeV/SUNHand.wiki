## Methoden ##
- **\_\_init\_\_(self, Device, Ui, Postman, parent = None)**
  - **Device**
    - **Typ** Device _(Classes/deviceClass.py)_
    - **Beschreibung** Device des Tabs
  - **Ui**
    - **Typ** String
    - **Beschreibung** Pfad zur .ui Datei
  - **Postman**
    - **Typ** Postman _(postman.py)_
    - **Beschreibung** postman Objekt

- **post(self, Sender, Message)** Wird bei einer an den Tab adressierten _"Post-Nachricht"_ aufgerufen
  - **Sender**
    - **Typ** String
    - **Beschreibung** Names des Absenders
  - **Message**
    - **Typ** String
    - **Beschreibung** Information der Nachricht