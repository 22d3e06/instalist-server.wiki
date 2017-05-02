Issue: [https://github.com/22d3e06/instalist-server/issues/4](https://github.com/22d3e06/instalist-server/issues/4)  
Elkészítette: Falvai Olivér (M1Y8AJ)  
Ellenőrizte: 

***

A unit tesztek lefedettségének méréséhez [JaCoCo](http://www.eclemma.org/jacoco/)t választottunk, az eredmények megjelenítéséhez pedig [Coveralls](https://coveralls.io)t.

A JaCoCo integrálása a build folyamatba gond nélkül ment, viszont a Coveralls hivatalosan csak Maven projekteket támogat, szerencsére találtam egy nemhivatalos Gradle plugint ([coveralls-gradle-plugin](https://github.com/kt3k/coveralls-gradle-plugin)). A `build.gradle` módosításon kívül szükséges volt még a `.travis.yml` fájlt is szerkeszteni, hogy a sikeres build után lefuttassa a JaCoCo és Coveralls taskokat. A teljesség kedvéért a README-be beleraktam a lefedettség mérő badge-t.

### Lefedettség

A kiindulási állapotban 81% volt a teszt lefedettsége a projektnek.

TODO: képernyőkép a végső százalékról
