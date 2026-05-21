# Encapsulació

L’**encapsulació** és un dels pilars fonamentals de la programació orientada a objectes. Consistix a agrupar dades i comportament dins d’un objecte, i controlar com s’accedix i es modifica el seu *estat intern*.

La idea principal és que un objecte ha de ser com una «caixa negra». Des de fora podem utilitzar-lo, però no hauríem de manipular directament el seu interior sense control.

Això evita molts errors, protegixla coherència de les dades i facilita el manteniment del programari.

En programes menuts pot semblar poc important, però en projectes grans és essencial.L’encapsulació permet canviar la implementació interna d’una classe sense afectar la resta del programa.

Suposem la següent classe:

```python
class Alumne:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat
```

Des de fora de la classe podem fer:

```python
a1 = Alumne("Carles", 18)
a1.edat = -5
```

Encara que Python ho permet, l’objecte queda en un estat incoherent, perquè una edat negativa no té sentit.

L’encapsulació intenta evitar precisament això: que qualsevol part del programa puga modificar arbitràriament l’estat intern dels objectes.


En Python, l’accés als atributs no és com en altres llenguatges com *Java* o *C++*, on l’accés als atributs que delimitat per paraules reservades com *private*, *protected* i *public*.

La filosofia de Python és la de no limitar l’accés als atributs, assumint que el programador sap el que està fent. Enlloc de limitar, usa **convencions** per indicar quin ús és el recomanat.

## Atributs protegits

Per convenció, quan un atribut comença amb un guió baix, es considrea un **atribut intern o protegit**. Això indica que no s'hauria d'utilitzar directament des de fora de la classe, al menys que siguem conscients del que estem fem.

**EXEMPLE**

```python
class CompteBancari:
    def __init__(self, titular, saldo):
        self.titular = titular
        self._saldo = saldo
```

Ací, *`_saldo`* es considera un atribut **intern** i el codi extern no hauria de fer:

```python
compte._saldo = 999999		# Es pot fer, però es considera una mala pràctica.
```

## Atributs privats (name mangling)

Python oferix un mecanisme addicional utilitzant doble guió baix:

```python
self.__pin
```

Quan un atribut comença amb `__`, Python aplica automàticament un procés anomenat **name mangling**.  Este mecanisme modifica internament el nom de l’atribut per dificultar l’accés des de fora de la classe.

```python
class Targeta:
    def __init__(self, pin):
        self.__pin = pin

t = Targeta(1234)
print(t.__pin)			# AttributeError
```

A primera vista pot semblar que *`__pin`* és un atribut privat, però el que realment ha passat és que Python ha reanomenat internament l’atribut.

Quan Python troba un atribut com:
```python
self.__nom
```

el transforma internament en:

```python
self._NomClasse__nom
```

Per exemple:
```python
class Base:
    def __init__(self, nom):
        self.__nom = nom
```

internament es convertix aproximadament en:

```python
self._Base__nom
```

Per esta raó, el següent codi continua funcionant:

```python
b = Base("ordinador")
print(b._Base__nom)         # ordinador
```

En Python, l’encapsulació es basa més en convencions i responsabilitat del programador que en restriccions estrictes del llenguatge.

El *name mangling* no existix per a crear privacitat absoluta. El seu objectiu principal és evitar accessos accidentals, reduir conflictes de noms en herència (ja ho vorem) i indicar clarament que l’*atribut és intern a la classe*.




