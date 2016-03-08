# A mérés célja

A mérés célja az Alkalmazásfejlesztés c. tárgy során megismert git, valamint a C++11 új nyelvei elemeinek gyakorlása.

# Felkészülés a mérésre

A következő témaköröket érdemes átnézni:

1. git alapok: init, add, commit, branch, pull, fetch, config, cherry-pick stb.
1. C++ ismétlés: osztályok, privát és publikus adattagok, operátorok túlterhelése
1. C++11 nyelvi elemek: extended initializer list, auto kulcsszó, explicitely defaulted and deleted functions, lambda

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

    delete[] shapes;
}
~~~

# Kötelező mérési feladatok

Az alábbiak a mérésen kötelezően elvégzendő feladatok. Utána természetesen nagyon örülünk, ha a kiegészítő feladatok közül is elkészítesz néhányat.
A kérdések és a megoldandó feladatok task-list jellegűen vannak kiemelve. Nem kell bekattintani (nem is lehet).

## A környezet és a mérés leadása

A mérés során egy újonnan létrehozott git repositoryban fogtok dolgozni. A mérés mellé jegyzőkönyvet kell készíteni, amibe a következők kerüljenek:

1. rövid magyarázat a feladatok során meghozott tervezési döntésekhez,
1. a mérési útmutatóban szereplő kérdésekre válaszok.

A git repositoryt és a jegyzőkönyvet egy .zip fájlba csomagolva az AUT portálra kell feltölteni.

A mérést egy virtuális gépen végezzük, amin a Lubuntu nevű Linux disztribúció fut. A virtuális gép indítása:

1. VMWare Player indítása
1. Linux image kikeresése (`D:\Users\VPCImages\`)
1. Zöld play gomb megnyomása (ha kérdezi, hogy másoltuk vagy áthelyeztük az image-et, akkor a másolást kell választani)

A virtuális gépet teljes képernyőre lehet állítani:

VMWare Playert teljes Full Screen módba kell kapcsolni a felső ikonsorban. Utána a Linux start menüjérében a Preferences/Monitor Settings-et kiválasztva 1280x1024-es felbontást kell választani.

A forráskód írásához a Geany nevű IDE-t fogjuk használni. A C++11-re elvileg fel van készítve, ha mégsem, akkor így lehet beállítani:

Build/Set Build Commands, Compile és Build sorokba a Command mezőt ki kell egészíteni az `std=c++11` flaggel.

Terminálban fogjuk futtatni a kódot, illetve a gitet is innen használjuk.

TODO terminál indítása

## 1. feladat: git ismétlés

Linux rendszereken minden felhasználónak van egy saját mappája a `/home` könyvtárban. A `cd` parancs paraméter nélküli hívása az aktuális user home-jába léphetünk.

- [ ] Hozz létre egy új mappát alkfejl (`mkdir alkfejl`) néven a home könyvtáradba. Inicializálj egy üres git repót.

A következő lépés a git konfigurálása. Minden opciót megadhatunk globális vagy repository-szinten a `--global` kapcsoló elhagyásával. A paraméterek állításának szintaxisa a következő:

    git config [--global] <paraméter neve> <paraméter értéke>

Pl. a `user.name` állítása:

    git config user.name "Jakab Gipsz"

vagy globálisan (minden git repóra, ha nincs más definiálva):

    git config --global user.name "Jakab Gipsz"

A következő paramétereket állítsd be:

* color.ui legyen globálisan auto, ettől színes lesz a git status/diff kimenete
* user.name a mostani repositoryra legyen a neved
* user.email a mostani repositoryra legyen az email címed
* push.default legyen globálisan current (ez a paraméter garantálja, hogy mindig az ugyanolyan nevű távoli branchre pusholjuk az aktuális branchet. A laboron nem fogunk pusholni, de érdemes ismerni.)
* core.editor legyen a kedvenc parancssoros szövegszerkesztőd, ez fog megnyílni commit message-ek írására
