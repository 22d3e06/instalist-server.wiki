Issue: [https://github.com/22d3e06/instalist-server/issues/6](https://github.com/22d3e06/instalist-server/issues/6)  
Elkészítette: Huszti Dorottya (F9MLB3)  
Ellenőrizte: 

***

Leírás: A projekt egészét tekintve próbáltam azokat a területeket jobban lefedni unit tesztekkel, melyeket eddig nem teszteltünk. Ezért egyrészt a modellekre készítettem unit teszteket, mert ezekre eddig egyetlen teszt sem vonatkozott. Másrészt a controller osztályok tesztjei is korlátozottak voltak, eredetileg csak az AuthControllerTest létezett. Ehhez még elkészítettem a CategoryControllerTest és a ProductControllerTest-eket is. Ezek olyan alapvető funkciókat vizsgálnak, mint az add, update, delete.