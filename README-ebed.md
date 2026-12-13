# Záchrana z bahna
Příběh Ebed-melecha a Jeremiáše pro aplikaci Biblická dobrodružství.

- Čtyři ilustrované kapitoly, české předčítání od každé kapitoly, čtyřpanelový komiks, vysvětlivky, verš a otázky k zamyšlení.
- Odkazy na Jeremiáše 38,1–13 a 39,15–18 v Bible21. Převyprávěné repliky v komiksu nejsou doslovné biblické citace.
- V atlasu bod Jeruzalém. Mapa je schéma bez měřítka a bez domnělé polohy jímky.
- Pět otázek s vysvětlením a dvě odemykané hry. Nejlepší výsledek kvízu a jednorázové bonusy se ukládají do stávajícího pokroku náhledu; kvíz dává nejvýš 30 hvězdiček, každá hra 5.
- Nemění klíč stávajícího pokroku, nevyžaduje nový účet ani backend.

## Použití
Patch vychází z repozitáře `mirole04-ux/aplikace-bible`, commit `16ab5c182d19f8ca564eceb001776778a3e4726f`.
V jeho pracovní kopii: `git apply --check zachrana-z-bahna.patch`, potom `git apply zachrana-z-bahna.patch`.
Nebo v odpovídající verzi soubory překopírujte ze složky `soubory/` a zachovejte strukturu `assets/`.

Pro místní náhled z kořene repozitáře: `python -m http.server 8765`.
Přímá cesta je `http://localhost:8765/#/story?id=ebed-melech`. Příběh lze najít také vyhledáváním názvu.
Předčítání používá hlas prohlížeče stejně jako zbytek aplikace; čeština závisí na dostupných hlasech zařízení.
