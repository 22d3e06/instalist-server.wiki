Issue: [https://github.com/22d3e06/instalist-server/issues/4](https://github.com/22d3e06/instalist-server/issues/4)  
Elkészítette: Falvai Olivér (M1Y8AJ)  
Ellenőrizte: Matkovics Gábor (LAXFOA)

***

A unit tesztek lefedettségének méréséhez [JaCoCo](http://www.eclemma.org/jacoco/)t választottunk, az eredmények megjelenítéséhez pedig [Coveralls](https://coveralls.io)t.

A JaCoCo integrálása a build folyamatba gond nélkül ment, viszont a Coveralls hivatalosan csak Maven projekteket támogat, szerencsére találtam egy nemhivatalos Gradle plugint ([coveralls-gradle-plugin](https://github.com/kt3k/coveralls-gradle-plugin)). A `build.gradle` módosításon kívül szükséges volt még a `.travis.yml` fájlt is szerkeszteni, hogy a sikeres build után lefuttassa a JaCoCo és Coveralls taskokat. A teljesség kedvéért a README-be beleraktam a lefedettség mérő badge-t.

### Lefedettség

A kiindulási állapotban 81% volt a teszt lefedettsége a projektnek.

### Ellenőrzés

Összehasonlítottam a projekten végzett [változtatásokat](https://github.com/22d3e06/instalist-server/commit/cf840d2a9925c49d9f2204868a2a3520fc0e2dbe) a plugin [dokumentációjával](https://github.com/kt3k/coveralls-gradle-plugin#use-with-jacoco-plugin). 

Átnéztem a végső [reportot](https://coveralls.io/builds/11332022): a kódlefedettség 82.01% a lefedetlen kód jelentős része [Exception-dobás](https://coveralls.io/builds/11332022/source?filename=src%2Fmain%2Fjava%2Forg%2Fnoorganization%2Finstalist%2Fserver%2Fcontroller%2Fimpl%2FEntryController.java#L55), valamint [if-return páros](https://coveralls.io/builds/11332022/source?filename=src%2Fmain%2Fjava%2Forg%2Fnoorganization%2Finstalist%2Fserver%2Fmodel%2FCategory.java#L70). 
