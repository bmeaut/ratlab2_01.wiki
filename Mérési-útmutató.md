# Tartalom
[1. feladat](#1-feladat)

[2. feladat](#2-feladat)

[3. feladat](#3-feladat)

[4. feladat](#4-feladat)

[5. feladat](#5-feladat) (kiegészítő feladat)

[6. feladat](#6-feladat) (kiegészítő feladat)

# Segédletek

[Git és Cpp segédlet](https://github.com/bmeaut/ratlab2_01/wiki/Git-%C3%A9s-Cpp-seg%C3%ADts%C3%A9g)

[Kiskérdések](#kisk%C3%A9rd%C3%A9sek)

# A mérés célja

A mérés célja az Alkalmazásfejlesztés c. tárgy során megismert git, valamint a C++11 új nyelvei elemeinek gyakorlása.

# Felkészülés a mérésre

A következő témaköröket érdemes átnézni:

1. git alapok: init, add, commit, branch, pull, fetch, config, cherry-pick stb.
1. C++ ismétlés: osztályok, privát és publikus adattagok, operátorok túlterhelése
1. C++11 nyelvi elemek: extended initializer list, `auto` kulcsszó, explicitely defaulted and deleted functions, lambda

## Gyakorlófeladat

Készíts alakzatokat kezelő programot. A következő alakzatokat kell kezelni: Point, Shape, Rectangle, Triangle. Két pont összege és különbsége képezhető. A téglalapnak és a háromszögnek van kerülete és területe. Ha jól dolgoztál, az alábbi kódrészletnek működnie kell:

~~~c++
int main() {
    Point p1{0, 0}, p2{3, 4};
    Shape* shapes[2];
    shapes[0] = new Rectangle{2, 3};
    shapes[1] = new Triangle{5, 6, 7.2};

    std::cout << "Distance between p1 and p2: " << p2-p1 << std::endl;
    std::cout << "Area of rectangle: " << shapes[0]->getArea() << std::endl;
    std::cout << "Perimeter: " << shapes[0]->getPerimeter() << std::endl;

    delete shapes[0];
    delete shapes[1];
}
~~~

# Kötelező mérési feladatok

Az alábbiak a mérésen kötelezően elvégzendő feladatok. Utána természetesen nagyon örülünk, ha a kiegészítő feladatok közül is elkészítesz néhányat.
A kérdések és a megoldandó feladatok task-list jellegűen vannak kiemelve. Nem kell bekattintani (nem is lehet).
A mérés közben használható ez a [Cpp segédlet](https://github.com/bmeaut/ratlab2_01/wiki/Git-%C3%A9s-Cpp-seg%C3%ADts%C3%A9g).

## A környezet és a mérés leadása

A mérés során egy újonnan létrehozott git repositoryban fogtok dolgozni. A mérés mellé jegyzőkönyvet kell készíteni, amibe a következők kerüljenek:

1. rövid magyarázat a feladatok során meghozott tervezési döntésekhez,
1. a mérési útmutatóban szereplő kérdésekre válaszok.

A git repositoryt és a jegyzőkönyvet egy .zip fájlba csomagolva az AUT portálra kell feltölteni.

A mérést egy virtuális gépen végezzük, amin az Elementary OS nevű Linux disztribúció fut. A virtuális gép indítása:

1. VMWare Player indítása
1. Linux image kikeresése (`D:\VPCImages\RATLAB06`)
1. Zöld play gomb megnyomása (ha kérdezi, hogy másoltuk vagy áthelyeztük az image-et, akkor a másolást kell választani)

A virtuális gépet teljes képernyőre lehet állítani:

VMWare Playert teljes Full Screen módba kell kapcsolni a felső ikonsorban. Előfordulhat, hogy a Linuxot is nagyobb felbontásra kell állítani, amit az Applications gombra (bal felső sarok) kattintva a Display settings (gépelésre megjelenik) alatt 1280x1024-es felbontás választásával lehet megtenni.

A forráskód írásához a Geany nevű IDE-t fogjuk használni (ízlés szerint a VIM is választható). A C++11-re elvileg fel van készítve, ha mégsem, akkor így lehet beállítani:

`Build -> Set Build Commands`, Compile és Build sorokba a Command mezőt ki kell egészíteni az `std=c++11` flaggel.

Terminálban fogjuk futtatni a kódot, illetve a gitet is innen használjuk.

A jegyzőkönyvet lehet a host Windows alatt írni MS Wordben vagy pedig a Linuxokra telepített Abiword programmal.

### Egyéb hasznos beállítások

1. Angol kiosztásra válthatunk a jobb felső sarokban lévő feliratra kattintva.
1. Az ablakkezelő támogatja a tiling rendezést, oldalra húzva egymás mellé lehet rendezni az ablakokat.

## 1. feladat: git alapok

Linux rendszereken minden felhasználónak van egy saját mappája a `/home` könyvtárban. A `cd` parancs paraméter nélküli hívása az aktuális user home-jába léphetünk.

- [ ] Hozz létre egy új mappát alkfejl (`mkdir alkfejl`) néven a home könyvtáradba. Inicializálj egy üres git repót.

A következő lépés a git konfigurálása. Minden opciót megadhatunk globális vagy repository-szinten a `--global` kapcsoló elhagyásával. A paraméterek állításának szintaxisa a következő:

    git config [--global] <paraméter neve> <paraméter értéke>

Pl. a `user.name` állítása:

    git config user.name "Jakab Gipsz"

vagy globálisan (minden git repóra, ha nincs más definiálva):

    git config --global user.name "Jakab Gipsz"

A következő paramétereket állítsd be:

* `color.ui` legyen globálisan auto, ettől színes lesz a git status/diff kimenete
* `user.name` a mostani repositoryra legyen a neved
* `user.email` a mostani repositoryra legyen az email címed
* `push.default` legyen globálisan current (ez a paraméter garantálja, hogy mindig az ugyanolyan nevű távoli branchre pusholjuk az aktuális branchet. A laboron nem fogunk pusholni, de érdemes ismerni.)
* `core.editor` legyen a kedvenc parancssoros szövegszerkesztőd, ez fog megnyílni commit message-ek írására.

Hozz létre egy új fájlt `yoda.txt` néven és nyisd meg a kedvenc szövegszerkeszőnkkel. Írd bele a következőt:

~~~
"Do.
Or
do
not.
There
is
no
try."
 - Yoda
~~~

Commitold a fájlt a `yoda` branchre, a master maradjon üres. Érdemes minden lépés után git statust kérni.
A csapatod többi tagja is gitet használ.

- [ ] Add hozzá remote-ként a központi repositoryt (https://github.com/bmeaut/ratlab2_01.git) `aut` néven.

Már más is elkezdett dolgozni a `yoda` branchen, úgyhogy ezt merge-ölni kell a saját ugyanilyen nevű branchünkbe (segítség: `git branch -a` megjeleníti az összes branchet). Sajnos kézzel kell feloldani az ellentmondást a két `yoda.txt` fájl között.

- [ ] Oldd fel a conflictot. A conlict feloldását szövegfájlban tedd meg, ne használj mergetoolt. A rendszeren a default editort Scratch-nek hívják. A távoliak is elírtak valamit és te is elírtál valamit, a végeredmény ez legyen:

~~~
"Do
or
do
not.
There
is
no
try."
 - Yoda
~~~

- [ ] Commitold a javított fájlt a yoda-solution branchre.

## 2. feladat: Luke barangolása (C++ ismétlés és C++11 új nyelvi elemek)

Luke Skywalker barangol az univerzumban R2D2 társaságában. A feladatod R2D2 bugos szoftverének javítása és új funkciók implementálása.
A jelenlegi szoftver 3D koordináták kezelésére alkalmas, így modellezi a bolygók elhelyezkedését. A bolygókat az egyszerűség kedvéért pontként kezeli.

- [ ] Válts át a `planets-init` branchre, ahol a jelenlegi kódot megtalálod.

A program jelenleg annyit csinál, hogy az első parancssori argumentumként megkapott számú koordinátát hozza létre. Fordításhoz használhatod a Geany-t vagy közvetlenül fordíthatod a terminálban.

- [ ] Fordítsd le és futtasd.

Fordítás terminálban:

    g++ planets.cpp -Wall -std=c++11 -o planets

Magyarázat:
* `g++`: a gcc azon változata, amely a C++ könyvtárakat linkeli a C-s könyvtárak helyett
* `std=c++11`: a C++11 szabvány használata. Enélkül az új nyelvi elemekre fordítási hibát kapunk
* `-o coordinates`: a létrehozott bináris neve
* `-Wall`: összes warning megjelenítése

Sikeres fordítás esetén létrejön a coordinates futtatható állomány, amit a következő paranccsal tudsz hívni:

    ./planets 3

A kód szervezése nagyon rossz, de ennél egy még nagyobb problémát találsz. Emiatt lehet, hogy R2D2 egy idő után C3PO szintjére süllyed és egyre lassabb lesz.

- [ ] Javítsd ki a hibát és commitold a `planets-1-solution` branchen.

A solution architect úgy döntött, hogy a nyers tömbök helyett saját típust és STL tárolót kellene használni. Kivételesen te is egyetértesz vele, ezért visszaváltasz a `planets-init` branchra és másik megoldáson dolgozol. El is kezdett már a csoportod dolgozni a saját koordináta típus használatán, a main függvényt átírták ennek megfelelően, a többi rád vár.

- [ ] Válts vissza a `planets-init` branchre és merge-öld a kollégáid `aut/planets-coordinate` branch-ét ebbe a branch-be.

Tömb helyett a kollégáid STL vectort választottak, ami a kézi memóriafelszabadítást szükségtelenné teszi. A kiírásnál két új C++11-es megoldást is használnak: range-based for és az `auto` kulcsszó.

- [ ] Készíts saját Coordinate típust, amely 3 dimenziós koordináták kezelésére alkalmas! Lehet minden inline, nem kell .h fájlt használni.
- [ ] Kell-e destruktort írni? Miért?

A típus lehet ún. POD (plain old data) típus, tehát C stílusú struktúra (struct vagy class csak publikus adattagokkal).


- [ ] Az osztály mellé definiálj kiíróoperátort.
- [ ] A << operátort csak az osztályon kívül tudod definiálni. Miért?

Ha privátként definiáltad a koordinátákat, akkor szükséged lesz egy friend deklarációra a Coordinate osztályban.

- [ ] A megoldást commitold a `planets-coordinates-solution` branch-re.

## Smart pointerek

Nyers pointerek használata rengeteg nehezen észrevehető hibalehetőséget hordoz magában. Az egyik hibalehetőség a memóriaszivárgás, egy másik hibalehetőség a pointerrel visszatérő függvények kezelése. A pointerrel visszatérő függvények használatakor felmerül a kérdés, hogy ki felelős a memóriaterület felszabadításáért, vagyis ki a tulajdonosa az objektumnak (tulajdonos szemantika).

Ezekre a problémákra nyújtanak megoldást az **okos pointerek (smart pointer)**. A régi `auto_ptr`-t az új szabvány három pointerrel helyettesíti, a `unique_ptr`-rel, `shared_ptr`-rel és a `weak_ptr`-rel.

Közös tulajdonságuk, hogy egy nyers pointert tartalmaznak, és operátor túlterheléssel a pointereknél megszokott műveletek egy része elérhető: dereferálhatóak (`*`, illetve `->` operátorok). Mivel csak egy objektumra mutathat, tömbre nem, a pointer aritmetika tiltott.

Szinte mindig preferált valamilyen smart pointer használata nyers pointerek helyett.

### `std::unique_ptr`

A unique_ptr birtokolja a rá bízott objektumot (tulajdonos szemantika). Egy pointert pontosan egy unique_ptr birtokolhat, ezért a unique_ptr nem másolható (viszont move operator=-je van, de erre a laboron nem térünk ki). A unique_ptr megszűnésekor a rá bízott memória felszabadul. Mivel a unique_ptr-t általában a stacken hozzuk létre (tehát nem new hívással), pontosan tudjuk, hogy mikor fog megszűnni: a blokk végén vagy kivétel keletkezésekor. Ezt használja ki a RAII elv, amiről lejjebb szó esik.

### `std::shared_ptr` és `std::weak_ptr`

A `shared_ptr` a `unique_ptr`-rel szemben nem egyedül birtokolja a nyers pointert, hanem egy vagy több `shared_ptr` osztozik és akkor szabadul fel a memóriaterület, ha az utolsó `shared_ptr` is megszűnik. Ezt az ún. referenciaszámlálással oldja meg, tehát a memóriaterület mellett létezik egy számláló, ami számon tartja, hogy éppen hány `shared_ptr` hivatkozik az adott memóriaterületre. Akkor hívódik a destruktor, amikor ez a számláló nullára csökken.

A `weak_ptr` olyan hivatkozás egy `shared_ptr`-ek által birtokolt területre, ami nem növeli a referenciaszámláló értékét. A `weak_ptr` kiürül (`nullptr`-ré változik), ha az általa mutatott területre megszűnik minden `shared_ptr`.
A smart pointerek használatáról [itt olvashatsz bővebben](http://bmeaut.github.io/snippets/snippets/0121_Cpp11Ptr/0121_Cpp11Ptr.html)

## Resource Acquisition is Initialization

C++-ban mindig tudjuk, hogy pontosan mikor szűnik meg egy objektum vagyis mikor hívódik a destruktora. Stacken lévő változó esetén akkor hívódik a destruktor, amikor a változó kimegy a scope-ból:

1. vagyis a függvény végén,
1. a {}-vel határolt blokk végén, illetve
1. kivétel keletkezésekor a stack visszacsévélésével (stack unwinding),
1. dinamikusan foglalt (new) objektumok esetén a delete operátor használatakor.

Ezt a determinisztikusságot kihasználva nem csak a memóriakezelést bízhatjuk a destruktorra, hanem bármilyen más feladatot, pl. fájlok bezárását, tetszőleges erőforrás felszabadítását stb.
Ekkor az erőforrás automatikusan bezáródik, amikor az érte felelős objektum destruktora hívódik, és ezt magunk időzíthetjük (ellentétben a garbage collectoros nyelvekkel).

Ezt az elvet hívják RAII-nak (Resource Allocation is Initialization). Az elnevezés nem szerencsés, hiszen a destruktoron van a hangsúly. Ezt maga Bjarne Stroustrup is [beismeri, de már késő](https://youtu.be/nesCaocNjtQ?t=5438)

## 3. feladat: Bolygók tárolása

Luke elégedetlen a nyers koordináták tárolásával, és szeretné a bolyókat névvel ellátni.

- [ ] Hozz létre egy `Planet` típust, aminek a középpontján kívül neve is van. A nevet érdemes `std::stringben` tárolni.
- [ ] Öröklést vagy kompozíciót érdemes alkalmazni? Gondolj arra, hogy mi lenne, ha nem 3 dimenzióban dolgoznánk, hanem 2 dimenzióban. Vagy Descartes koordináták helyett polárkoordinátákat használnánk.  Praktikus-e a Planet osztályba “beledrótozni” a koordináták tulajdonságait?

- [ ] Készíts kiíró operátort, ami az alábbi formátumban írja ki a Bolygót.
    
    Naboo {1,2,3.4}

- [ ] Érdemes-e újsort írni a kiírás végén?

### Hold típus

- [ ] Készíts egy Moon típust, ami olyan, mint a Planet, csak tárolja azt a bolygót, amelyik körül kering. Segítségképpen készíts előtte osztálydiagramot.

Tudjuk, hogy egy bolygó addig nem szűnik meg, amíg legalább egy holdja van.

- [ ] Smart pointerekre hogyan “fordítanád le” ezt? Használd a megfelelő smart pointert a `Moon` osztályban. A smart pointerekhez include-olni kell a memory-t.

Az Alderaan felrobbantása után a lázadók csapatai megegyeztek abban, hogy egy bolygó elpusztulásakor automatikusan küldenek egy broadcast üzenetet, ami értesíti a közeli állomásokat.

- [ ] Készíts destruktort a Moonnak és a Planetnek is, ami kiírja a standard outputra, hogy melyik bolygó pusztult el:

~~~
Planet [Alderaan] destroyed.
~~~

vagy:

    Moon [Chenini] destroyed.

- [ ] Mire kell figyelni a Planet destruktoránál?

Figyeld meg, hogy mikor hívódik a destruktor. Mi történik, ha pl. egy ciklusban deklarálsz egy bolygót?

- [ ] Készíts kiíró operátort, ami a következő formátumban írja ki a Holdat (kerüld a kódismétlést):

    Chenini {3,4,5}, moon of Tatooine

A main függvényt még ne írd át.

- [ ] A mostani kódodat commitold a változtatásokat a `planets-moons-solution` branchre.

## 4. feladat: Bolygók beolvasása fájlból

A kollégáid már elkezdték használni a Planet és a Moon típusokat.
Készítettek egy `readPlanetsAndMoons` függvényt, ami fájlból olvassa a bolygókat és a holdakat és egy heterogén kollekciót készít. A kódjukat a `planets-readfile` branchre commitolták, ezt kell merge-ölni a jelenlegi branchedre. 

- [ ] Merge-öld a `planets-readfile` branchet és a conflictot szükség esetén kézzel oldd fel.

A main függvényben találsz egy példát RAII használatára.

- [ ] Miért érdemes ebben az esetben RAII-t használni?

Fordítsd le a programot. Sajnos futtatni nem tudod, mert hiányzik a bolygókat leíró fájl. Egy harmadik csapat programozó készített már egy `planets.txt`-t, amit az `aut/planets_txt` branch utolsó commitjában adtak hozzá. 

- [ ] A git cherry-pick paranccsal ezt a commitot hozd át a jelenlegi branchre.

Most már ki tudod próbálni a programot a planets.txt állománnyal.

    ./planets planets.txt

- [ ] Mi történik, ha kivétel keletkezik a bolygó hozzáadásakor (push_back)? A megoldást csomagoljuk inkább egy új osztályba.

# Kiegészítő mérési feladatok

Az alábbi mérési feladatok már nem kötelezőek, de teljesítésük erősen ajánlott a minél mélyebb tapasztalatszerzés érdekében. 

## 5. feladat: Útvonal típus

R2D2 bolygók és holdak közti szakaszokkal definiálja az útvonalat, amit neked egy osztályba kell csomagolnod (`Route`).
A `readPlanetsFromFile` függvényben használt heterogén kollekcióhoz hasonló adatszerkezetet érdemes választani, de lehetőleg new/delete nélkül.

- [ ] Milyen smart pointert alkalmaznál? Gondolj arra, hogy egy bolygó addig nem szűnik meg, amíg legalább egy útvonalnak része.
- [ ] Kell-e destruktort írni a Route osztályhoz?

- [ ] Készíts egy getRouteLength függvényt. Az sqrt használatához linkelned kell a math könyvtárat (a Geany automatikusan megteszi), amit az `-lm` opcióval tehetsz meg:

    g++ planets.cpp -Wall -std=c++11 -lm -o planets

A Route osztályt úgy tervezte meg a solution architect, hogy üresen jön létre és egyesével kell hozzáadni a bolygókat az `addPlanet` függvénnyel. Az útvonalak titkosak, véletlenül sem szeretnék, hogy másolat készüljön róluk.
C++11 előtt ezt úgy oldották meg, hogy a másoló konstruktort privátként definiálták, ezzel letiltva a fordító által generált másoló konstruktort. A privát másoló konstruktort kívülről nem lehetett véletlenül meghívni. C++11-ben le lehet explicit tiltani a fordító által generált függvényeket:

    MyClass(const MyClass&) = delete;

- [ ] Tiltsd le a másoló konstruktorát a Route osztálynak!

- [ ] Készíts egy `readRoute` függvént, ami a planets.txt-vel azonos formátumú fájlból olvas be bolygókat. Commitold a megoldást a `planets-readroute` branchre.

- [ ] Most írd át olyanra a read függvényt, hogy holdakat is be tudjon olvasni.

A fájlformátum megváltozik:

* az 1. sor megmondja, hogy hány bolygó lesz összesen
* a többi sor első karaktere M vagy P, ami azt jelöli, hogy hold (Moon) vagy bolygó (Planet), utána következnek mezők: name, x, y, z, majd Moon esetén annak a bolygónak az indexe, ami körül kering. Az index mindenképp már beolvasott bolygóra fog utalni.

Figyelj arra, hogy a Route nem biztos, hogy üres, amikor a függvény az olvasást kezdi.

- [ ] Merge-öld az `aut/moons_txt` branchet, aminek hatására megjelenik a moons.txt állomány a planets könyvtárban.
- [ ] Kell-e változtatni a Route osztály tárolóján? Ha jól csináltad, nem kell.

- [ ] Commitold a változtatásaidat a`planets-readmoon` branch-re. Mivel a változtatás nem backward-kompatibilis, git taggel jelezd ezt egyértelműen.

- [ ] Azt tapasztljuk, hogy kiíráskor a holdak is bolygóként íródnak ki. Miért lehet ez?
- [ ] Oldjuk meg a problémát az informatika alaptételével, vagyis "minden probléma megoldható plusz egy indirekcióval". Adj hozzá print metódusokat a Planet és a Moon osztályokhoz, a kiíróoperátorok pedig ezeket hívhatják. Egyáltalán szükség van-e két kiíróoperátorra?

- [ ] A végső megoldást commitold a planets-final branchre.

## 6. feladat: Lambda függvények gyakorlása

Rendezd a Route bolygóit:
1. név szerint
1. origótól vett távolság szerint.

A rendezéshez használd az std::sort függvényt, aminek 3. paramétere legyen a megfelelő lambda kifejezés.
Írd ki a rendezett bolygókat range-based for ciklussal.

# Kiskérdések

A mérés elején feltett kiskérdések az alábbiakhoz hasonlóak lesznek, de nem csak pontosan ezek lehetnek.

1. Mi az a staging?
1. Mi az `auto` kulcsszó és mire használható?
1. Mik a lambda függvények és mikor érdemes őket használni?
1. Mi a különbség a `shared_ptr` és a `unique_ptr` között?
1. Mikor hívódik a destruktor? Legalább három esetet sorolj fel!
1. Mi az a tulajdonos szemantika?
1. Nevezz meg 3 C++11 nyelvi elemet!
