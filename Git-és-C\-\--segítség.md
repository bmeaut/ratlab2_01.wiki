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

# Linux tippek

* Shift+Ctrl+T-vel nyithatunk új tabot a gnome-terminálban

