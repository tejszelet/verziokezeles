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
- a helyi repo és a GitHub repo összekapcsolása, úgy hogy a PAT(pesonal acces token) történjen a hitelesítés (token@):
    > git remote add origin https://token@github.com/tejszelet/....git
- az első push:
    > git push -u origin master
- további push:
    > git push