Issue: [https://github.com/22d3e06/instalist-server/issues/2](https://github.com/22d3e06/instalist-server/issues/2)  
Elkészítette: Huszti Dorottya (F9MLB3)  
Ellenőrizte: 

***

Leírás: Az 5. gyakorlat anyaga alapján beüzemeltem a SonarQube statikus ellenörző eszközt. A projekt eredetileg nem tartalmazott pom.xml fájlt, amire a SonarQube-nak szüksége lett volna. A pom.xml fájl generálásához a build.gradle fájlt kellett manipulálnom, ami ezekután elkészítette a projekthez a szükséges pom-ot. Ezután már sikeresen lefutott az összes teszt.

Az ellenőrzés eredménye azt mutatta, hogy a kódbna nincsen bug és sérülékenység, viszont 181 code smell sértést talált. A code smellek típusai:
* bennemaradt kikommentezett kódrészlet
* duplikált kódblokkok
* lokális változó neve nem megfelelő
* felesleges zárójelezések
* nem használt importok

Ezen kívül még azt is kimutatta az ellenőrzés, hogy a kód 8.3%-a duplikáció, ami 9 db duplikált blokkot jelent.

Végül az eszköz által jelzett hibákat javítottam: