# Verziókezelés git

- helyi repo létrehozása:
    > git init

- ellenőrzés: milyen fájlok változtak(az előző verzióhoz képest)
    > git status
- előkészítjük (stage) az új verzót, minden fájlt amiben történt módosulás:
    > git add .
- ellenőrzünk:
    > git status
- felhasználó név beállítása:
    > git config user.name "tejszelet"
- email cím beállítása:
    > git config user.email "zsomborhajma@gmail.com"
- az új verzió megstületése:
    > git commit -m "first commit"
- távoli repo létrehozása(github)