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

## A környezet és a mérés leadása

A mérés során egy újonnan létrehozott git repositoryban fogtok dolgozni. A mérés mellé jegyzőkönyvet kell készíteni, amibe a következők kerüljenek:

1. rövid magyarázat a feladatok során meghozott tervezési döntésekhez,
1. a mérési útmutatóban szereplő kérdésekre válaszok.

A git repositoryt és a jegyzőkönyvet egy .zip fájlba csomagolva az AUT portálra kell feltölteni.
