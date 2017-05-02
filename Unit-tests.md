Issue: [https://github.com/22d3e06/instalist-server/issues/6](https://github.com/22d3e06/instalist-server/issues/6)  
Elkészítette: Huszti Dorottya (F9MLB3)  
Ellenőrizte: Pohubi Zoltán (EYJIX1)

***

Leírás: A projekt egészét tekintve próbáltam azokat a területeket jobban lefedni unit tesztekkel, melyeket eddig nem teszteltünk. Ezért egyrészt a modellekre készítettem unit teszteket, mert ezekre eddig egyetlen teszt sem vonatkozott. Másrészt a controller osztályok tesztjei is korlátozottak voltak, eredetileg csak az AuthControllerTest létezett. Ehhez még elkészítettem a CategoryControllerTest és a ProductControllerTest-eket is. Ezek olyan alapvető funkciókat vizsgálnak, mint az add, update, delete.

Ellenőrzés:
Átnéztem a hozzáadott Unit testek kódját, megnéztem a Coverallsal által generált reportot, hogy valóban lefutottak-e a tesztek és hogy a kódbázis mekkora részét fedik. A tesztek lefutottak és a coverage emelkedett valamennyit, viszont nem sokat, mivel a már létező tesztek az új Unit tesztekben lefedett sorok egy részét már lefedték.
Viszont a model osztályokra nem létezett külön unit test, ami miatt az ezekben az osztályokban fellépő nem elvárt működés máshol kerülne jelzésre.

Új unit tesztek nélküli Coveralls report: [link](https://coveralls.io/builds/11316484)

Új unit tesztekkeli Coveralls report: [link](https://coveralls.io/builds/11332022)