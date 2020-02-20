# Git és C++11 labor

## Kiskérdések

A mérés elején feltett kiskérdések az alábbiakhoz hasonlóak lesznek, de nem
csak pontosan ezek lehetnek.

1. Mi az a staging?
1. Mi az `auto` kulcsszó és mire használható?
1. Mire jó a range-based for? Mutass rá egy példát.
1. Mik a lambda függvények és mikor érdemes őket használni?
1. Mi a különbség a `shared_ptr`, a `unique_ptr` és a `weak_ptr` között?
1. Mikor hívódik a destruktor? Legalább három esetet sorolj fel!
1. Mi az a tulajdonos szemantika?
1. Nevezz meg 3 C++11 nyelvi elemet!

## Segédletek

[Git és Cpp
segédlet](https://github.com/bmeaut/ratlab2_01/wiki/Git-%C3%A9s-Cpp-seg%C3%ADts%C3%A9g)

[Kiskérdések](#kisk%C3%A9rd%C3%A9sek)

## A mérés célja

A mérés célja az Alkalmazásfejlesztés c. tárgy során megismert git, valamint a
C++11 új nyelvei elemeinek gyakorlása.

## Felkészülés a mérésre

A következő témaköröket érdemes átnézni:

1. git alapok: init, add, commit, branch, pull, fetch, config, cherry-pick stb.
1. C++ ismétlés: osztályok, privát és publikus adattagok, operátorok
   túlterhelése
1. C++11 nyelvi elemek: extended initializer list, `auto` kulcsszó, explicitely
   defaulted and deleted functions, lambda

## Gyakorlófeladat

Készíts alakzatokat kezelő programot. A következő alakzatokat kell kezelni:
Point, Shape, Rectangle, Triangle. Két pont összege és különbsége képezhető. A
téglalapnak és a háromszögnek van kerülete és területe. Ha jól dolgoztál, az
alábbi kódrészletnek működnie kell:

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

Az alábbiak a mérésen kötelezően elvégzendő feladatok.  A mérés közben
használható ez a [Cpp
segédlet](https://github.com/bmeaut/ratlab2_01/wiki/Git-%C3%A9s-Cpp-seg%C3%ADts%C3%A9g)
valamint bármilyen online segítség (Stackoverflow stb.).

Mérési jegyzőkönyvet nem kell készíteni.  A .git mappát (és semmi mást!) egy
.zip fájlba csomagolva az AUT portálra kell feltölteni.

# Általános információk

A mérés során az 1. feladatot kivéve, a `master` branch-en kell dolgozni, az egyes feladatok
megoldásait külön commitokba kell elhelyezni és a commitokat tag-ekkel ellátni.
A kért tag-ek a feladatok végén szerepelnek. Egy commit taggelése az alábbi
módon történik:

~~~
git commit -m "descriptive commit message"
git tag <tag_name>
~~~

A mérés végén ellenőrizzétek, hogy megvannak-e a tag-ek a `git tag -l`
paranccsal.

A feladatok kiindulási kódjait különböző branch-ekről kell majd merge-ölni és
úgy módosítani (a masteren maradva).

A 2. feladat végéig TODO jelölések jelölik a kitöltendő rövid kódrészleteket,
utána viszont már teljes függvényeket, illetve forrásfájlokat kell megírnotok.

A laborgépeken Visual Studiot használunk a kód fordítására és Git Bash-t vagy
Powershellt a futtatásra, illetve a githez.  Lehet saját gépet és tetszőleges
fejlesztőkörnyezetet használni, de igyekezzetek standard nyelvi elemeket
használni.

## Projekt létrehozása

Hozz létre egy üres, verziókövetett C++ projektet `planets` néven. 

1. New Project
2. Visual C++ / General / Empty Project
3. Add to Source Control bepipálva
4. Create new directory for solution bepipálva.

Az új projekt mappája egyben egy git repo is lesz, amit Git Bash-ban
ellenőrizni is tudsz a `git status` paranccsal (ezt amúgy is érdemes gyakran
kiadni és a kimenetet figyelmesen elolvasni).

## 1. feladat. Git

## Git konfigurálása

A következő lépés a git konfigurálása. Minden opciót megadhatunk globális vagy
repository-szinten a `--global` kapcsoló elhagyásával. A paraméterek
állításának szintaxisa a következő:

    git config [--global] <paraméter neve> <paraméter értéke>

Pl. a `user.name` állítása:

    git config user.name "Jakab Gipsz"

vagy globálisan (minden git repóra, ha nincs más definiálva):

    git config --global user.name "Jakab Gipsz"

A következő paramétereket állítsd be:

* `color.ui` legyen globálisan auto, ettől színes lesz a git status/diff
  kimenete
* `user.name` a mostani repositoryra legyen a neved
* `user.email` a mostani repositoryra legyen az email címed
* `push.default` legyen globálisan current (ez a paraméter garantálja, hogy
  mindig az ugyanolyan nevű távoli branchre pusholjuk az aktuális branchet. A
  laboron nem fogunk pusholni, de érdemes ismerni.)
* `core.editor` a commit üzenetek írásához használt szövegszerkesztő. Az
  alapbeállítás a vim, de választhatod a notepad.exe-t.

## git kézi merge-ölés

Ebben a feladatban egy egyszerű merge conflictot fogunk kézzel feloldani.
Visual Studiora egyelőre nincs szükség. Hozz létre egy új szöveges fájlt a
`planets` repo főkönyvtárában `yoda.txt` néven az alábbi tartalommal:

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

Commitold a fájl a `task1-yoda` branch-re.

### Új remote hozzáadása

Add hozzá remote-ként a központi repositoryt
(https://github.com/bmeaut/ratlab2_01.git) `aut` néven.  Új remote-ot az alábbi
paranccsal tudsz hozzáadni:

    git remote add <remote neve> <url>

A remote hozzáadása önmagában semmilyen adatforgalmat nem generál, kézzel kell
leszednünk az adatot az új remote szerverről:

    git fetch <remote neve>

Ekkor a távoli branch-ek megjelennek `aut/branch_neve` néven az alábbi
paranccsal:

    git branch -a

Ha jól csináltad a git beállításokat az 1. feladatban, akkor a távoli branch-ek
automatikusa követése is működik, ami azt jelenti, hogy az ugyanolyan néven
létrehozott lokális branch-ek automatikusan követni fogják a távoli
branch-eket. A `task1-yoda` branch-re ez még nem igaz, hiszen azt fetch előtt
hoztuk létre.  Már más is elkezdett dolgozni a `task1-yoda` branchen, úgyhogy
ezt merge-ölni kell a saját ugyanilyen nevű branchünkbe.  Merge-öld az
`aut/task1-yoda` branch-et a saját `task1-yoda` branch-edbe.  Az eltérő közös
history miatt szükség lesz a `--allow-unrelated-histories` kapcsolóra.  Sajnos
kézzel kell feloldani az ellentmondást a két `yoda.txt` fájl között.  Egyszerű
merge-öt hajtunk végre, ezért nem szükséges mergetool használata, kézzel oldjuk
fel. A szöveges fájlt megnyitva ilyesmit láthatunk (példa
[innen](https://git-scm.com/docs/git-merge)):

~~~
Here are lines that are either unchanged from the common
ancestor, or cleanly resolved because only one side changed.
<<<<<<< yours:sample.txt
Conflict resolution is hard;
let's go shopping.
=======
Git makes conflict resolution easy.
>>>>>>> theirs:sample.txt
And here is another line that is cleanly resolved or unmodified.
~~~

Az első kiemelt részlet a mi fájlunkból származik:

~~~
<<<<<<< HEAD
én kódrészletem
=======
~~~

alatta pedig a merge-ölni kívánt branchből származó kódrészlet:

~~~
=======
kollégáim kódrészlete
>>>>>>> másik-branch
~~~

Kézi merge-öléskor az összes ilyen blokkot (lehetnek jóval hosszabbak) fel kell oldanunk. A végeredményben ne szerepeljenek a >>>, <<<<, ===-vel kezdődő sorok.
A conflictok feloldása után a következő parancsokat kell kiadni:

    git add merged_file.txt
    git commit -m "merge remote implementation of Moon"

A kapott
conflictot oldd fel úgy, hogy a fájl a végén így nézzen ki:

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

Ügyelj rá, hogy a megoldásod a `task1-yoda` branch-en commitolva legyen (`git
status` első sora megmondja az aktuális branch-et).

**TAG** A megoldásnak szánt commitot a `task1-solution` taggel lásd el.

## 2. feladat: Coordinate típus

Menj vissza a master branch-re és ne hozz létre több lokális branch-et.

### Visual Studio projekt létrehozása

A mérés további részében C++-ban fogunk fejleszteni Visual Studioban.  A gitet
továbbra is Git Bash-ban használjuk.  Hozz létre egy új üres C++ projektet,
amibe a verziókövetőből érkező fájlokat Existing File-ként fogjuk hozzáadni.
Merge-öld a `task2-start` branch-et, ezen található a kiindulási kód.  Négy új
fájl érkezett:

1. `coordinate.h`: `Coordinate` osztály definíciója,
1. `coordinate.cpp`: a `Coordinate` metódusainak váza,
1. `task2.cpp`: a main függvény a `Coordinate` használatával,
1. `coordinates.txt`: beolvasandó koordináták.

Visual Studioban add hozzá az új fájlokat a projekthez (Files jobb klikk, Add /
Existing Item).  Tanulmányozd az osztályt és a használatát is. Nézd meg, hogy
épülnek fel a .h és a .cpp fájlok. [Itt](https://prog2.cppftw.org/ea02/#6)
találsz egy emlékeztetőt.

Töltsd ki a hiányzó részeket és fordítsd le a programot.

Git Bash-ban próbáld ki a programot:

    Debug\planets.exe <path to coordinates.txt>

**TAG** commitold a megoldást és lásd el a `task2-1-solution` taggel.

Merge-öld a `aut/task2-distance` branch-et. A `coordinate.h`-ban lehet
conflict, ezt oldd fel kézzel.  Nézd meg a módosításokat a `task2.cpp` fájlban.
Készítsd el a `Coordinate::distance` függvényt, ami két koordináta távolságát
kiszámolja. A függvénynek két verziója legyen: tagfüggvény és globális
függvény. Kerüld a kódismétlést. Csak a `coordinate.cpp` fájlt módosítsd.

**TAG** commitold a megoldást és lásd el a `task2-2-solution` taggel.

## 3. feladat: Star típus

Merge-öld a `task3-start` branch-et. Három új fájlt kapsz, ezeket add hozzá a
solutionhöz:

1. `sphere.h`: a `Sphere` osztály definíciója. Ez lesz a `Star` és később a
   `Planet` ősosztálya. Ezt az osztályt nem kell módosítanod. A `Sphere`
   osztályban találsz több konstruktort is, amiknek megírását a fordítóra
   bízzuk az ún. _explicitly-defaulted constructor_ új nyelvi elemmel. A
   `=default;` azt fejezi ki, hogy a fordító által generált konstruktor
   implementáció megfelel az igényeinknek.
1. `task3.cpp`: a 2. feladat main függvénye. Mivel csak egy `main` függvény
   lehet egy projektben, a `task2.cpp`-ben nevezd át a main függvényt
   `main_task1`-re,
1. `stars.txt`: csillagok listája.

Hozz létre egy új osztályt `Star` néven (`star.h`, `star.cpp`). A `Star` a
`Sphere` leszármazottja, egyetlen extra attribútuma a típus, amit egy karakter,
de az egyszerűség kedvéért tárold stringben.  Terheld túl az `operator<<`-t
úgy, hogy az alábbi formátumban írja ki a csillagot:

    Star name: Sun, type: S, location: {0, 0, 0}

### Lambda függvények

A `task3.cpp`-ben találsz egy példát lambda függvény használatára. Az
`std::sort` (opcionális) harmadik paramétere az összehasonlítófüggvény, ami
megmondja két elem közül, hogy melyik van előrébb a sorban. Ha nem adunk meg
semmit, akkor az elemekre definiált `<` operátort próbálja használni vagyis pl.
számokra nagyság szerinti rendezést kapnánk. A `Star` típusra ez jelenleg nincs
definiálva az `operator<`. Két választásunk van: készítünk egy < operátort, ami
két csillag közül mondja meg, hogy melyik van előbb a sorban, vagy megadunk egy
összehasonlítófüggvényt, ahogy a példában is látható. Az első példában a lambda
függvény explicit megadja a paraméterek típusát (`const Star&`), azonban ez
sokszor auto-re cserélhető.

Rendezd más módokon is a csillagokat:

1. Nevük hossza szerint növekvő sorrendben.
1. A típusuk mint elsődleges kulcs és a nevük mint másodlagos kulcs szerint.
   Tehát minden A típusú előbb van, mint a B típusúak, több ugyanolyan típusú
   közül pedig a neveik ABC rendje dönt. Érdemes kihasználni, hogy a típus
   mindig egyetlen karakter.
1. A naptól vett távolságuk szerint. Ehhez érdemes hozzáadni egy `distance`
   metódust a `Star` osztályhoz, ami két csillag távolságát adja vissza. Kerüld
   a kódismétlést, a koordinátákhoz már létezik egy `distance` függvény. A nap
   (`Sun`) már létre van hozva. Ehhez a lambda kifejezésnek capture-ölnie kell
   a `Sun` objektumot.
   
**TAG** commitold a megoldást és lásd el a `task3-solution` taggel.

## 4. feladat: Planet típus és a smart pointerek

Merge-öld a `task4-start` branch-et. Két új resource fájlt kapsz, a
`planets.txt`-t és a `orbits.txt`-t.

Készíts egy `Planet` típust, ami a `Sphere`-ből származik le és az extra
attribútumai egy nap hossza percben mérve (lengthOfDay), és az, hogy a bolygó
lakható-e (habitable). Készíts konstruktort, ami egy stringből inicializálja 
a bolygót. A formátum a `planets.txt`-ből kiolvasható.

A mainben cseréld le a csillagok tárolását `std::shared_ptr` (`#include
<memory>`)-eket tartalmazó vectorra és használd a `make_shared` függvényt a
csillagok példányosítására.

Adj egy `orbit` attribútumot a csillagokhoz, ami az adott csillag körül keringő
bolygókra mutató `weak_ptr`-eket tartalmazza egy vectorban. Az `orbits.txt`
tartalmazza, hogy melyik bolygó melyik csillag körül kering. Töltsd fel a
csillagok `orbit` vektorait a megfelelő bolygókkal.

Mivel a csillagok csupán weak pointereket tartalmaznak a bolygókra, nincsenek a
bolygó életciklusához kötve és a bolygók megszűnéséről "nem értesülnek". A weak
pointer mögötti objektum létezését az `.expired()` függvénnyel lehet
ellenőrizni. Készíts olyan `Star` metódust, ami megszámolja, hogy hány még élő
bolygója van a csillaghoz tartozó naprendszernek.

Készíts `Star` metódust, ami kiszámolja a csillaghoz tartozó naprendszer
átmérőjét. Ügyelj arra, hogy már nem létező bolygókat ne vegyen figyelembe.

Adj hozzá egy `describeOrbit` metódust a `Star`-hoz, ami leírja a
csillagrendszert a következő adatokkal:

- átmérő
- bolygók listája (koordináták nélkül) a csillagtól távolodó sorrendben
- a bolygók mellett érdemes jelölni, hogy melyik lakható, pl. Bolygo (h)
- a napok relatív hossza. 1 a legrövidebb nap a rendszerben, ennek többszörösei
  a több. Ha pl. a legrövidebb nap nominálisan 1000 perc, a második legrövidebb
  1500 perc, a relatív hosszok 1.0 és 1.5
- amit még hasznosnak gondoltok

Mutasd be az elkészített függvények használatát a mainben.

**TAG** commitold a megoldást és lásd el a `task4-solution` taggel.

# Érdekességek

[A Visual Git Reference](https://marklodato.github.io/visual-git-guide/index-en.html)

[Move smart pointers in and out functions in modern C++](https://www.internalpointers.com/post/move-smart-pointers-and-out-functions-modern-c)

[C++ rvalue references and move semantics for beginners](https://www.internalpointers.com/post/c-rvalue-references-and-move-semantics-beginners)

[A beginner's look at smart pointers in modern C++](https://www.internalpointers.com/post/beginner-s-look-smart-pointers-modern-c)


