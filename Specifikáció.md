# Ebéd szinkronizálós weboldal

## Fő funkciók

* user regisztráció / login /use 3rdparty login
* csoportok létrehozása / csoportba belépés és csoportból kilépés
* csoportokon belül mindenki jelezheti, hogy ő innentől már ráér enni vagy kihagyja
  * amikor mindenki jelezte ezt
    * a csoport minden tagja valamilyen formában értesítést kap, hogy indulhatnak
    * a tagok "ráérek enni" flag-je visszaáll alapállapotba

## Auth részletek

* a felhasználók képesek fiókot létrehozni a weboldalon
* a felhasználók képesek fiókot törölni
* jelszó reset
* fiók adatok megváltoztatása
* oauth 3rdparty login

## Csoportok részletek

* a felhasználók képesek csoportokat létrehozni
* a csoportoknak van neve és leírása
* a csoportlétrehozó (továbbiakban tulaj) tud csoportot törölni
* a felhasználók képesek csoportok közt keresni
* a felhasználók képesek csoportokba felvételt kérni
* a csoporttagok vissza tudják igazolni a felvételkéréseket
* a tulajok adhatnak notifucationt függetlenül a visszajelzésektől
* egy felhasználó több csoport tagja is lehet
* a tulajok fel tudnak venni kérés nélkül is felhasználókat

## Jelzés részletek

* a csoport-tag felhasználók képesek jelezni, hogy ráérnek enni vagy kihagyják az ebédet
* a csoport-tag felhasználók képesek ellenőrizni a tagok "ráérnek enni" állapotát
* a csoport-tag felhasználók értesítést kapnak, ha minden tag jelezte, hogy ráér enni (csak azok akik pozitív visszajelzést adtak)
* a csoport-tag felhasználók "ráérek enni" állapota alaphelyzetbe áll az értesítés után