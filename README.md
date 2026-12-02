# BlackSector Fire Alarm Creator — 1.0.5

## Telepítés

1. Állítsd le a korábbi `blacksector_firealarm_test` tesztresource-ot. A kézzel elhelyezett tesztpropokat távolítsd el, hogy ne legyen duplikáció.
2. Másold be a fő resource-t a szerver resources mappájába, a meglévő assets resource mellé. A `blacksector_firealarm_assets/stream` mappába a jóváhagyott callpoint, V8 beacon (OFF és ON), hat sprinkler és füstérzékelő exportált YDR/YTD/YTYP fájljait másold. A ZIP nem tartalmazza a helyi Blender-exportok bináris fájljait.
3. Futtasd az `install.sql` fájlt. Meglévő 1.0.0 adatbázisnál is futtasd újra a frissítés előtt, adatbázis-mentés után. A meglévő sorokat megtartja, és szükség esetén létrehozza a `pitch` mezőt 0 alapértékkel. A Security Creator tábláit nem használja és nem módosítja.
4. A `config/config.lua` fájlban válaszd ki az ESX vagy QBCore frameworköt és az értesítést. Alapértelmezés: ESX, fejleszto rang; QBCore esetén god.
5. A server.cfg-ben az es_extended (vagy qb-core), oxmysql és ox_target után:

```cfg
ensure blacksector_firealarm_assets
ensure blacksector_firealarm
```

6. Játékban `/firealarmcreator`. Hozz létre csoportot, válassz modellt és helyezd el. Az eszközök eredeti mennyezeti/fali tengelye megmarad.

## Elhelyezés

Nyilak: mozgatás a kamerához képest; PageUp/PageDown: magasság; görgő: forgatás; Shift+görgő: finom forgatás; vészlámpánál Ctrl+görgő: függőleges forgatás (5°; Ctrl+Shift+görgő: 0,1° az alapbeállítás szerint); E: mentés; Backspace: megszakítás. A lerakott eszközök mozgathatók és törölhetők. A vészlámpa dőlésszöge mentéskor, riasztáskor és újraindításkor megmarad.

## Működés

A kézi tűzjelző bárki által használható OX Targettel. A riasztás a saját csoport lámpáit és sprinklereit aktiválja. A füstérzékelők adják a távolságfüggő OGG hangot. A kapcsolón a hang külön némítható. Nincs PIN. A lámpa a működő V8 két modellje között vált, a villogást a modell natív fénye végzi. Az érzékelő natív állapotjelzője folyamatosan villog. A sprinkler a tesztelt V3 beállításokat használja, a GTA saját részecskeeffektjével és natív elázással.

A csoport beállításaiban a hangerő, hallótávolság, érzékelési távolság és automatikus aktiválás állítható. A sprinkler beállítások globálisan a configban találhatók. Automatikus tűzérzékelés: közeli játékos kliense által látott natív GTA-tüzek, nem valódi füstszimuláció; kliensjelentés, szerveroldali közelség- és állapotellenőrzéssel, nem szerveroldalon bizonyított tűz. A füstforrásokhoz az alábbi konfiguráció és integráció áll rendelkezésre. Tűzoltás kliensenként a natív StopFireInRange alapján történik. A hang a legközelebbi/legerősebben hallható aktív érzékelőhöz igazodik (nem teljes térhangzás). A csoport aktív állapota és némítása SQL-ben megmarad.

A katalógusban illusztrált SVG képek vannak; később valódi modellrenderre cserélhetők. Az OGG a korábbi Security Creator eredeti alarm.ogg fájlja.

## Újraindítás

`restart blacksector_firealarm` — az assets resource maradjon futva. A teljes csomag FiveM játékon belüli tesztelése szükséges. Elsőként két különálló csoportot, az eszközök mentését és a hangot ellenőrizd.


## Füstforrások (1.0.4)

Emote-parancs, emote-név, animáció, scenario, itemhasználat vagy item birtoklása önmagában nem indít riasztást. A korábbi `ReportSmoke` szerverexport és `smokeDetected` hálózati event megszűnt.

A `Config.SmokeDetection.Props` listájában szereplő, ténylegesen létrejött és kézhez/játékoshoz csatolt vagy kéz/száj közvetlen közelében lévő propok füstforrásnak minősülnek. A prop helyét ellenőrizzük, nem az emote-parancs kiadásának helyét. Ez a prop jelenlétének felismerése, nem bizonyítja, hogy az adott cigaretta éppen ég. A `DetectWorldProps` alapból ki van kapcsolva; bekapcsolva a lerakott hálózati propokat is érzékeli. A `HorizontalRadius` alapból 3 m; az eszköz alatt, a csoport beállított háromdimenziós érzékelési távolságán belül kell lennie a forrásnak. Az automatikus érzékelés legyen bekapcsolva.

A `Particles` lista a hálózati `ptFxEvent` eseményből ismert GTA effektneveket tartalmazza. A csatolt hálózati effekt helyét a szerver az entity helyével közelíti. A helyi GTA részecskék általános lekérdezésére nincs támogatott API. Helyi, loopolt effekt integrációja: a tényleges effekt létrehozása után hívd meg a kliens resource-ban:

```lua
exports.blacksector_firealarm:ReportSmokeParticle('core', 'ent_amb_smoke_cig', particleHandle, smokeEntity, vector3(0,0,0))
```

A handle-nek aktívnak kell lennie, az entity-nek léteznie kell. Az offset opcionális. Az effekt megszűnésekor a regisztráció automatikusan törlődik. Az asset/effect szerepeljen a configban; saját effekt nevét add meg. A kliensoldali prop/effektjelentések szerveroldali modell- (hálózati propnál), távolság-, bucket- és állapotellenőrzéssel működnek; lokális prop és részecske esetében nem teljesen szerveroldalon bizonyíthatók. A `CheckLineOfSight` alapból false; a hatótávon belüli falakon keresztüli érzékelés lehetséges. `Debug = true` a kliens F8-ban és a szerverkonzolon diagnosztikát ad.

## Vészlámpa forgatása

A mentés után a szerver a pitch/heading értékét visszaolvassa az adatbázisból, és csak egyezés esetén jelez sikeres mentést. Az SQL betöltés explicit oszloplistát használ. A kliens kvaternióval forgatja a preview és a végleges OFF/ON lámpát. A `Config.RotationDebug = true` esetén a szerverkonzolban `SQL SAVE beacon #... heading=... pitch=...` és restart után `SQL LOAD beacon #... heading=... pitch=...` jelenik meg. A két értéknek egyeznie kell. Ha egy korábbi mentés már 0 fokot tárolt, azt egyszer újra kell beállítani.

Frissítés 1.0.3-ról: a teljes fő resource cseréje, egyedi config esetén a SmokeDetection blokk cseréje és RotationDebug átvétele. Új SQL nem szükséges, ha a pitch oszlop már létezik. A meglévő modellek, NUI, OGG és sprinkler változatlanok. Játékbeli teszt szükséges.


## Elektronikai füstforrások (1.0.5)

A `Config.SmokeDetection.Electronics.Models` listában szereplő monitorok friss törése, sérüléseseménye, sérülésjelzőjének változása vagy egészségvesztése ideiglenes füstforrásként kezelhető. A lista modellszámokkal is bővíthető. A már sérült monitor első megfigyelése önmagában nem riaszt; a sérülést játék közben érzékelni kell. `SmokeDuration` az érzékelés ideje, nem a GTA grafikai effekt hossza. A `DetectDamage = false` csak törésjelzésre korlátozza a fallbacket. Ez sérülésalapú közelítés, nem a grafikus füst közvetlen mérésének igazolása. Ha a konkrét MLO objektuma nem ad sérülésállapotot, a fallback sem garantált. `DebugUnknownModels = true` esetén a helyi `entityDamaged` eseményben szereplő, nem konfigurált objektum hash-e az F8 konzolban látható; felvehető a listába. A kamerák, általános szikrázás, por és gőz nem kerültek az engedélyezett források közé.

A hálózati `ptFxEvent` füstlistája bővült a `core` általános füst, generátorfüst, cigarettafüst és elektromos tűz effektjeivel. A kizárólag helyi, motor által automatikusan létrehozott effektek nem enumerálhatók általánosan; más resource által indított helyi loopolt effekt a meglévő `ReportSmokeParticle` exporttal regisztrálható. Nem indítunk mesterséges füstöt, és nem reagálunk emote-parancsra. A helyi sérülésjelentés kliensalapú; a szerver közelséget, csoportot, bucketet, hálózati objektumnál modellt ellenőriz, de a sérülés vagy helyi füst ténye szerveroldalon nem bizonyítható.

Frissítés 1.0.4-ről: a fő resource cseréje (egyedi config esetén az Electronics blokk és a Particles bővítés átvétele), új SQL vagy assets nem szükséges.
