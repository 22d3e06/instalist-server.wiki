Issue: [https://github.com/22d3e06/instalist-server/issues/2](https://github.com/22d3e06/instalist-server/issues/2)  
Elkészítette: Huszti Dorottya (F9MLB3)  
Ellenőrizte: Falvai Olivér (M1Y8AJ)

***

Leírás: Az 5. gyakorlat anyaga alapján beüzemeltem a SonarQube statikus ellenőrző eszközt. A projekt eredetileg nem tartalmazott pom.xml fájlt, amire a SonarQube-nak szüksége lett volna. A pom.xml fájl hiányát a build.gradle fájl manipulálásával sikerült megoldanom. Ezután már sikeresen lefutott az összes teszt.

Az ellenőrzés eredménye azt mutatta, hogy a kódban nincsen bug és sérülékenység, viszont __181__ code smell sértést talált. A code smellek típusai:
* bennemaradt kikommentezett kódrészlet
* duplikált kódblokkok
* lokális változó neve nem megfelelő
* felesleges zárójelezések
* nem használt importok

Ezen kívül még azt is kimutatta az ellenőrzés, hogy a kód 8.3%-a duplikáció, ami 9 db duplikált blokkot jelent.

Végül az eszköz által jelzett code smellek egy részét javítottam, hogy javítsam a kód minőségét:
* code smellek száma 181-ről 158-ra csökkent
* márcsak a kód 7.4%-a duplikáció, ami a duplikált blokkok számának csökkenését jelenti

_Update (Falvai Olivér)_:
* Ellenőriztem, és én is javítottam code smell-eket, már csak 57 van.
* A duplikáció már csak 6.2%

Bizonyíték a Sonarqube beüzemeléséről:
![Sonarqube screenshot](http://i.imgur.com/z03jdst.png)