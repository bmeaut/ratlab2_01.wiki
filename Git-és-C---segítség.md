# Git

## Git remote hozzáadása

    git remote add aut https://github.com/bmeaut/ratlab2_01.git

# C++

## Inicializáló lista

A tagváltozókat inicializáló listán inicializálhatjuk:

~~~c++
class A {
    int a, b, c;
public:
    A(int x, int y, int z): a{x}, b{y}, c{z} {}
};

class B {
    double d;
public:
    B(int a, int b, int c, double d): A{a, b, c}, d{d} {}
};
~~~
## Öröklés

~~~c++
class A {
    int a;
public:
    A(int a): a{a} {}
};

class B: public A {
    int b;
public:
    B(int a, int b): A{a}, b{b} {}
};

~~~