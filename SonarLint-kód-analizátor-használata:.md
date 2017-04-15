**Feladat megoldója: Stasz Balázs (BD8P7P)**

A SonarLint plugin telepítése után a VerbalExpressions projektben beállítottam a References -> Analyzers -> Open Active Rule Set menüpont alatt, hogy a SonarAnalyzer.CSharp ruleset minden egyes, általa nem megfelelőnek vélt kód részletre Warning-ot dobjon. A három osztályban összesen 45 javasolt változtatás volt.

A VerbalExpressions/CommonRegex osztályban 2 változtatás történt. Az első egy túl hosszúnak ítélt sor, melyet egy egyszerű sortörés megoldott. A második egy üres, statikus konstruktor, mely felesleges volt, így törlésre került.

A VerbalExpressions/RegexCache osztályban leszármazási és zárolási javaslatok születtek. A privát Key osztály bár implementált egy Equals(object) metódust, de nem implementálta az IEquatable<T> interface-t. A SonarLint javaslata szerint implementáltam és megírtam az Equals(Key) metódust is. A másik jelentősebb javaslat a Get() metódusban volt. A metódus a this objektumra zárolt, így felesleges holtpont kockázatát hordozta. Létrehoztam egy új objektumot (private static readonly object lock_object = new object()), ami a zárolásra szolgál.

A VerbalExpressions/VerbalExpressions osztályban volt a legtöbb javaslat. Ezek legfőképp default értékek használata helyett overload használata és zárójelezési hiányosságokban merültek ki. Az osztályba több új metódus került, amelyek a default paramétereket hivatottak felváltani.

A módosítások elvégzése után a teszteket újra lefuttattam. Mind a 63 teszt sikeresen lefutott.

