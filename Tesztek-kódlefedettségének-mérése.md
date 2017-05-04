### Feladat megoldója: Purgai Gergely (GJU7ZQ)
A feladatot úgy próbáltam megoldani, hogy a CI eszköz a build-elés és tesztelés során készítse el a tesztek kódlefedettségéről szóló jelentést, amit majd a Codecov.io eszközzel vizsgálhatunk. Először a Travis CI-t próbáltam meg kibővíteni. A kódlefedettséget a SharpCover nevű eszközzel vizsgáltam, azonban ennek kimenete nem XML, és nem is emberileg olvasható. Ezután megpróbáltam Mono környezetben a monocov eszközt, azonban XML generálásnál rengeteg könyvtárt hiányolt, így nem sikerült működésre bírni a Codecov eszközzel együtt.
Némi keresés után az OpenCover eszközt vizsgáltam meg, mivel ez is támogatja a C# programok kódlefedettségének vizsgálatát NUnit tesztekkel. Ez az eszköz nem támogatja a Mono környezet, amit a Travis CI használ, így másik CI eszközt próbáltam ki, ez pedig az AppVeyor. Githubon engedélyeztem az AppVeyor és a Codevoc hozzáférést és megpróbáltam build-elni a projektet. Az első build sikertelen volt, mivel nem volt jelen az nunit.framework könyvtár. Nekiláttam az appveyor.yml fájl megírásához. Mivel a projektben van nuget menedzsment(packages.config fájlok), így az appveyor.yml-ben a nuget használatát engedélyeztem, beállítottam, hogy Release módban build-eljen és hol találhatóak a tesztek. Mivel az AppVeyor környezetében van beépített NUnit ConsoleRunner, így a build sikeres volt, a tesztek lefutottak sikeresen. Ezután az OpenCover használatához Visual Studio-ban feltelepítettem az eszközhöz tartozó nuget csomagot és az appveyor.yml fájlban a tesztek futtatása után gyakorlatilag az OpenCover eszközzel futtattam a teszteket, ami egy Codecov.io számára használható jelentést generált, amit azonnal fel is töltünk. Miután megtaláltam a megfelelő szintaktikát, a Codecov.io oldalon megjelent a kódlefedettség és a projekt README fájljához hozzáadtam a Codecov oldalon megadott badge-t. 
A VerbalExpressions-hoz készült tesztek kódlefedettsége: 77.66 %
(A teljes lefedettség 91,59 %, de ebben a Unit tesztek is benne vannak).
Észrevételek: 
A lefedetlen kódrészletek egy része abból áll, hogy egy értéket soha nem kérdeztünk le, vagy nem ellenőriztük, hogy a függvény dob-e ArgumentNullException-t.
Az egyik korábbi feladatban a SolarLint javaslata alapján a default értékes függvények szét lettek választva, így az újonnan keletkezett függvények kódja nincs lefedve.
Le nem fedett részek az eredeti program és tesztek alapján:
* public VerbalExpressions Replace(string value) függvényben a tényleges csere nincs tesztelve.
* public VerbalExpressions RemoveModifier(char modifier) függvényben a SingleLine opciót soha nem távolítjuk el.
* public VerbalExpressions WithAnyCase(bool enable) függvényben nem teszteltük, hogy a hozzáadott "i" Modifier-el is 
  megfelelően működik-e.
* public VerbalExpressions WithOptions(RegexOptions options) függvény nincs tesztelve.
* A Unit tesztekben egy kivételt úgy ellenőrzünk, hogy azt nem dobja a program. Ezt várjuk, azonban az a kódrészlet nem fut le. Helyette érdemes lehet olyan Assert-et használni, ahol kifejezetten azt várjuk, hogy ne dobjon kivételt a program.

A lefedettség itt tekinthető meg: https://codecov.io/gh/IETTeam/CSharpVerbalExpressions