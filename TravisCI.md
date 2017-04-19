## Feladat 1: CI beüzemelése TravisCI használatával

Issue: https://github.com/22d3e06/instalist-server/issues/1

Elkészítette: Pohubi Zoltán László (EYJIX1)

Ellenőrizte: Matkovics Gábor (LAXFOA)

***

Leírás:
Gyakorlati anyag és a TravisCI saját dokumentációja alapján létrehoztam a lokális repo klónomban a '.travis.yml' fájlt, amit aztán egy commitban feltöltöttem. Erre a commitra már lefutott kapásból egy sikeres Travis build. ([commit](https://github.com/22d3e06/instalist-server/commit/75bc54bedce3f141b0b98eb07a0d582ecfe9433d), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/221869456))

A automatikus teszt futtatás működését megerősítendő, szándékosan megváltoztattam az egyik teszt osztályt, hogy elbukjon. A várt eredménynek megfelelően a következő build valóban sikertelen teszteléssel végződött. ([commit](https://github.com/22d3e06/instalist-server/commit/5ff02d643545e6af54931745928b291c2f741006), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/221871389))

Ezt a változtatást utána reverteltem, így a következő build ismét sikeres volt. ([commit](https://github.com/22d3e06/instalist-server/commit/cbf9af0870c693c1e6a1092a68523b6967cbbd83), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/221874681))

Utolsó lépésként hozzáadtam a travis config fájlhoz a cachelés bekapcsolásához szükséges részeket. ([commit](https://github.com/22d3e06/instalist-server/commit/b94e4da90c904e7b26510a66f119a3a8538c574c), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/221875564))

Ellenőrzés:

Leellenőriztem a hozzáadott fájlokat a Travis dokumentációja alapján:
https://docs.travis-ci.com/user/languages/java/#Overview
https://docs.travis-ci.com/user/languages/java/#Projects-Using-Gradle
https://docs.travis-ci.com/user/languages/java/#Testing-Against-Multiple-JDKs

Megnéztem a módosított tesztet, és a hozzá tartozó Travis-buildet.

Módosítottam egy másik tesztet, hogy elbukjon. A hozzá tartozó Travis-build egy hibás tesztet adott az elvárásnak megfelelően ([commit](https://github.com/22d3e06/instalist-server/commit/2642e46cc107ee84abd959b27e5dfdc00cc81440), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/223623044)).

A módosítást revert-elve a Travis-build újra sikeres volt ([commit](https://github.com/22d3e06/instalist-server/commit/87f6ce8537802fe073edfdbc894d5b7a4bfafa38), [TravisCI](https://travis-ci.org/22d3e06/instalist-server/builds/223626989)).