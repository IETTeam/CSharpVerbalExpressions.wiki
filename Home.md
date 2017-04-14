# **Travis-ci beüzemelése:**

### Feladat megoldója: Tóth Tamás (HOWX18)

### Feladat átnézője: Győri Mihály (PFGIXS)

A feladat elvégzése során elsőnek a travis dokumentációját néztem át, annak érdekében, hogy megtudjam, milyen .travis.yml fájl létrehozása szükséges a helyes használathoz. A commitokban nyomon követhető, hogy elsőnek csak a buildelésért felelős elemet raktam be a fájlba, ami bár lebuildelte a projektet, de a teszteket nem futtatta le. 

A projekt leírásából kiderül, hogy a tesztek futtatásához szükséges az NUnit test futtató. Erre találtam példát a travis dokumentációjában is, viszont mint azt a commitok is mutatják, itt már nem volt egyszerű megtalálni a megfelelő verziót.

Ahogy azt több commit is mutatja, a travis kimenetének függvényében változott folyamatosan a .travis.yml fájl is, illetve az abban használt verziók. Majd végül a kódot átnézve, találtam meg, hogy a projekt az NUnit legalább 3.0.1-es verzióját követeli meg. Ezt kipróbálva, kiderült, hogy itt változtak a tesztfuttató fájlai, mert a kívánt .exe file-t nem találta a futtató.

A probléma megoldását a stackOverFlow oldalon sikerült megtalálni, ahol kiderült, hogy lehet a helyes .exe-t megtalálni. Ezt beírva a .travis.yml file-ba már sikeresen lefutott a build és a tesztek is.

Végezetül a readme file-ba bekerült egy status mutató badge, ami mutatja, hogy áll épp a travis futtatás.