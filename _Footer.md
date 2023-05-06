# Konfig
## Időjárás
Az időjárás beállításai a **cfgWeather** konfigurációs fájlban találhatóak. Itt számos beállítási lehetőség közül választhatunk, amelyek befolyásolják az időjárási körülményeket a játékban.

A csapadékmennyiség csökkentéséhez a **Rain** és **Fog** beállításokat kell módosítanunk. A Rain értéke az aktuális eső intenzitását határozza meg, míg a Fog az aktuális köd sűrűségét szabályozza.

Ezeknek az értékeknek a csökkentéséhez csökkentenünk kell az értéküket. Azonban érdemes figyelembe venni, hogy az időjárás a játékélmény része, és ha túl sokat módosítunk rajta, akkor az hatással lehet a játékosok élményére.

Példul az **overcast** értéke 0,2-re lett állítva, ami azt jelenti, hogy az égbolt felhősödése alacsonyabb lesz. Az **fog** értéke 0,1-re lett állítva, ami azt jelenti, hogy a köd sűrűsége alacsonyabb lesz. Az **rain** értéke is 0,1-re lett állítva, ami azt jelenti, hogy az eső intenzitása is csökkent.

A **fog** beállítása felelős a köd mennyiségéért a játékban. A <current actual=""> értéket kell csökkenteni, hogy kevesebb legyen a köd. Az "actual" attribútum értéke a köd intenzitásának aktuális értéke, az "time" attribútum az idő, amire a jelenlegi értékről az új értékre vált, és a "duration" attribútum a köd új értékének tartózkodási ideje. Például, ha az "actual" értéket 0.05-re állítjuk, akkor az 0,05 intenzitású köd lesz a játékban.

Az eső mennyiségének csökkentése érdekében a következő módosításokat teheted a konfigurációs fájlban:

Az "actual" értéket növeld, amely az eső jelenlegi mennyiségét jelöli, például "actual = 0.2" -re állítsd.
Az "end" értéket csökkentsd a "thresholds" részben, amely azt jelzi, hogy mekkora felhőtakaró esetén esik az eső. Például állítsd be "end = 60" -ra, hogy csak 60% felhőtakaró esetén legyen esős időjárás.
A "time" és a "timelimits" értékeket is növeld megfelelően, hogy az eső kevesebb ideig tartson és ne változzon olyan gyorsan, például "time = 180" és "timelimits min = 600, max = 1200" -ra állítsd.

A DayZ konfigurációs fájljaiban a villámlások intenzitásának beállítása a <lightning> tag-nél található. Az alapértelmezett beállításokban a villámok intenzitása nincs túl magasra állítva, de ez könnyen megváltoztatható. A következő példa egy magasabb villám intenzitást állít.
A <current actual="1.0"> tag értékét lehet növelni, hogy magasabb legyen a villámok intenzitása. A <timelimits> és a <changelimits> tagok segítségével beállítható, hogy milyen gyakran és milyen mértékben változzon a villámok intenzitása. Ne felejtsd el, hogy az intenzív villámok a játék teljesítményét is csökkenthetik, így fontos, hogy az optimális beállításokat használd.

A <storm> tag a szeles időjárási viszonyokat és a villámokat befolyásolja. Az alábbiakban megtalálhatók az egyes attribútumok jelentései:

density: A vihar intenzitásának beállítása. 0.0 és 1.0 közötti értékkel lehet beállítani, ahol 0.0 esetén nem lesz vihar, 1.0 esetén pedig a legintenzívebb vihart kapjuk. A nagyobb értékek erősebb széllel, erősebb villámlással és hevesebb esővel járnak.

threshold: Az érték azt határozza meg, hogy mekkora felhőzet esetén induljon be a vihar. Az érték 0.0 és 1.0 közötti lehet, ahol 0.0 esetén a legkisebb felhőzet is elegendő a vihar kirobbanásához, 1.0 esetén pedig csak a legnagyobb felhőzet esetén indul be a vihar.

timeout: Az idő, amíg a vihar tart. A számodra megfelelő időt számodra beállíthatod, például itt 25 másodperc lett megadva.

Ha nagyobb villámokat szeretnél, akkor a density attribútum értékét növelheted. Minél nagyobb az érték, annál nagyobb és erősebb lesz a villámok mennyisége. Ne felejtsd el, hogy a nagyobb viharok és villámok több erőforrást igényelhetnek a szerveren, ami befolyásolhatja az optimalizáltságot.
A density értéke csak 0 és 1 közötti tizedes tört lehet, például 0.1, 0.2, 0.3, ..., 0.9, 1.0. Tehát nem lehet 1.5 az értéke. A 1.0 a legmagasabb sűrűségű vihar, ami már nagyon gyakori villámlásokat eredményez.

Ebben a [Példában](https://github.com/Meszi84/DayzServerConfig/blob/master/cfgweather.xml) gyengébb köd, hosszabb tiszta idő, 60% felhösödésnél kezd el esni az eső ami 15 percig tart.

## Saját zászló és karpánt
Készítsünk egy mappát a modunknak legyen ez a **MyMod**
<MyMod> mappán belül egy **data** mappát hozzunk létre ebben lesznek a képek. (képek 512x256 paa formátumban kell legyenek)
Irjuk meg a config.cpp
[Példa](https://github.com/Meszi84/DayzServerConfig/blob/master/CustomFlags_config.cpp)
**Mappa struktura a modban:** 
![Mappa struktura](https://imgur.com/wt2Loiy.png)