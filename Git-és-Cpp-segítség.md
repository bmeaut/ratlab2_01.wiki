# Git tippek

## Git remote hozzáadása

    git remote add aut https://github.com/bmeaut/ratlab2_01.git

## Mit adjunk hozzá a verziókövetőhöz?

A binárist nem szabad hozzáadni a verziókövetőhöz, ezért veszélyesek a következő parancsok:

~~~
git add .
git add -A
~~~

## git merge

A laboron egyszerű merge-öket fogunk csinálni, ezért nem szükséges mergetool használata. A szöveges fájlt megnyitva ilyesmit láthatunk (példa [innen](https://git-scm.com/docs/git-merge)):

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

## Egyéb

* új branch létrehozásakor a lokális változtatások megmaradnak, nem muszáj commitolni. Ez nem igaz merge-ölésre, ekkor commitolni kell az utolsó változtatásainkat.

# C++

## Inicializáló lista

A tagváltozókat inicializáló listán inicializálhatjuk:

~~~c++
class A {
    int a, b, c;
public:
    // C++11-es inicializáló szintaktika (uniform initializer syntax)
    // a régi ez volt: A(int x, int y, int z): a(x), b(y), c(z) {}
    A(int x, int y, int z): a{x}, b{y}, c{z} {}
};

~~~
## Öröklés

~~~c++
class A {
    int a;
public:
    // egy konstruktora van az A osztálynak, 
    // ezzel a default (paraméter nélküli) konstruktort letiltjuk
    A(int a): a{a} {}
};

class B: public A {
    int b;
public:
    // az ősosztálynak is hívódik valamelyik konstruktora.
    // Ha nem mondjuk meg melyik hívódjon, a default konstruktort próbálja meghívni,
    // azonban az nem létezik, emiatt explicit meg kell hívni egy konstruktort
    B(int a, int b): A{a}, b{b} {}
};

~~~

## Smart pointerek

Nyers pointerek használata rengeteg nehezen észrevehető hibalehetőséget hordoz
magában. Az egyik hibalehetőség a memóriaszivárgás, egy másik hibalehetőség a
pointerrel visszatérő függvények kezelése. A pointerrel visszatérő függvények
használatakor felmerül a kérdés, hogy ki felelős a memóriaterület
felszabadításáért, vagyis ki a tulajdonosa az objektumnak (tulajdonos
szemantika).

Ezekre a problémákra nyújtanak megoldást az **okos pointerek (smart pointer)**.
A régi `auto_ptr`-t az új szabvány három pointerrel helyettesíti, a
`unique_ptr`-rel, `shared_ptr`-rel és a `weak_ptr`-rel.

Közös tulajdonságuk, hogy egy nyers pointert tartalmaznak, és operátor
túlterheléssel a pointereknél megszokott műveletek egy része elérhető:
dereferálhatóak (`*`, illetve `->` operátorok). Mivel csak egy objektumra
mutathat, tömbre nem, a pointer aritmetika tiltott.

Szinte mindig preferált valamilyen smart pointer használata nyers pointerek
helyett.

### `std::unique_ptr`

A unique_ptr birtokolja a rá bízott objektumot (tulajdonos szemantika). Egy
pointert pontosan egy unique_ptr birtokolhat, ezért a unique_ptr nem másolható
(viszont move operator=-je van, de erre a laboron nem térünk ki). A unique_ptr
megszűnésekor a rá bízott memória felszabadul. Mivel a unique_ptr-t általában a
stacken hozzuk létre (tehát nem new hívással), pontosan tudjuk, hogy mikor fog
megszűnni: a blokk végén vagy kivétel keletkezésekor. Ezt használja ki a RAII
elv, amiről lejjebb szó esik.

### `std::shared_ptr` és `std::weak_ptr`

A `shared_ptr` a `unique_ptr`-rel szemben nem egyedül birtokolja a nyers
pointert, hanem egy vagy több `shared_ptr` osztozik és akkor szabadul fel a
memóriaterület, ha az utolsó `shared_ptr` is megszűnik. Ezt az ún.
referenciaszámlálással oldja meg, tehát a memóriaterület mellett létezik egy
számláló, ami számon tartja, hogy éppen hány `shared_ptr` hivatkozik az adott
memóriaterületre. Akkor hívódik a destruktor, amikor ez a számláló nullára
csökken.

A `weak_ptr` olyan hivatkozás egy `shared_ptr`-ek által birtokolt területre,
ami nem növeli a referenciaszámláló értékét. A `weak_ptr` kiürül (`nullptr`-ré
változik), ha az általa mutatott területre megszűnik minden `shared_ptr`.  A
smart pointerek használatáról [itt olvashatsz
bővebben](http://bmeaut.github.io/snippets/snippets/0121_Cpp11Ptr/0121_Cpp11Ptr.html)

## Resource Acquisition is Initialization

C++-ban mindig tudjuk, hogy pontosan mikor szűnik meg egy objektum vagyis mikor
hívódik a destruktora. Stacken lévő változó esetén akkor hívódik a destruktor,
amikor a változó kimegy a scope-ból:

1. vagyis a függvény végén,
1. a {}-vel határolt blokk végén, illetve
1. kivétel keletkezésekor a stack visszacsévélésével (stack unwinding),
1. dinamikusan foglalt (new) objektumok esetén a delete operátor használatakor.

Ezt a determinisztikusságot kihasználva nem csak a memóriakezelést bízhatjuk a
destruktorra, hanem bármilyen más feladatot, pl. fájlok bezárását, tetszőleges
erőforrás felszabadítását stb.  Ekkor az erőforrás automatikusan bezáródik,
amikor az érte felelős objektum destruktora hívódik, és ezt magunk időzíthetjük
(ellentétben a garbage collectoros nyelvekkel).

Ezt az elvet hívják RAII-nak (Resource Allocation is Initialization). Az
elnevezés nem szerencsés, hiszen a destruktoron van a hangsúly. Ezt maga Bjarne
Stroustrup is [beismeri, de már késő](https://youtu.be/nesCaocNjtQ?t=5438)


# Linux tippek

* Shift+Ctrl+T-vel nyithatunk új tabot a gnome-terminálban

