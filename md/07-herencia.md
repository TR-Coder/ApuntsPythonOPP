# Herència

## Necessitat de l'herència
Imaginem que estem dissenyant un programa i creem les següents classes:

```python
class Gos:
    def __init__(self, nom):
        self.nom = nom

    def dormir(self):
        print(f"{self.nom} està dormint.")

    def menjar(self):
        print(f"{self.nom} està menjant.")
```

```python
class Gat:
    def __init__(self, nom):
        self.nom = nom

    def dormir(self):
        print(f"{self.nom} està dormint.")

    def menjar(self):
        print(f"{self.nom} està menjant.")
```

Com es pot observar, les classes `Gos` i `Gat` compartixen el mateix atribut i els mateixos mètodes. Esta duplicació de codi fa que el codi siga més difícil de mantindre i augmenta la probabilitat de comente errors. Per exemple, si necessitarem modificar el comportament de `dormir()`, hauríem de canviar-lo en les dos classes. La OPP resol este problema amb la **herència**.

## Concepte d'herència

La **herència** és un mecanisme de la POO que permet crear una classe nova (anomenada **classe filla** o **subclasse**) a partir d'una de ja existent (anomenada **classe mare** o **superclasse**). La *classe filla* hereta automàticament tots els atributs i mètodes de la *classe mare*, el que evita duplicar codi. A més, permet afegir nous atributs i mètodes, o bé  modificar el comportament dels existents per a adaptar-los a les seues necessitats.

La herència es basa en una relació del tipus «**és un**». És a dir, la *classe filla* és un tipus especial o concret de la *classe mare*.

Per exemple:

* Un `Gos` és un `Animal`.
  
* Un `Professor` és una `Persona`.

* Un `CotxeElectric` és un `Cotxe`.

La herència és adequada quan es dona alguna de les següents condicions:

* **Compartició d'estructura o comportament**<br>
  Diferents classes necessiten utilitzar els mateixos atributs o mètodes.

* **Reutilització de codi**<br>
  Volem evitar la duplicació de codi escrivint la lògica comuna en un sol lloc.

* **Relació d'identitat ("és un")**<br>
  Té sentit lògic que la *subclasse* siga tractada com si fóra la *classe base*. Per exemple: un Gos és un Animal, o un Cotxe és un Vehicle.

## Sintaxi de la herència

La sintaxi bàsica de l’herència és:

```python
class Subclasse(ClasseBase)
    pass
```

Per exemple:

```python
class Animal:
    pass

class Gos(Animal):
    pass
```

Esta relació indica un jerarquia, de manera que:

- *`Animal`* és la **classe base** o **classe mare** de *`Gos`*.

- *`Gos`* és la **classe derivada**, **classe filla** o **subclasse** d'`Animal`.


## Heretar atributs i mètodes

Suposem que tenim la *classe base*:

```python
class Animal:
    def __init__(self, nom):
        self.nom = nom

    def dormir(self):
        print(f"{self.nom} està dormint.")
```

Ara creem la *subclasse*:

```python
class Gos(Animal):
    pass
```

Tot i que *`Gos`* està buit, hereta automàticament:

* L’atribut `nom`.

* El constructor `__init__()`.

* El mètode `dormir()`.

Per tant, podem executar codi com:

```python
g = Gos("Kuki")
g.dormir()          # Kuki està dormint.
```

Quan Python no troba un atribut o mètode en la *subclasse*, el busca automàticament en la *classe base*.


## Afegir nou comportament

Una *subclasse* també pot afegir funcionalitats pròpies.

Seguint amb l'exemple anterior:

```python
class Gos(Animal):
    def lladrar(self):
        print(f"{self.nom} diu: guau guau!")
```

D'esta manera, un `Gos` ja pot lladrar:

```python
g = Gos("Kuki")
g.dormir()      # Kuki està dormint.
g.lladrar()     # Kuki diu: guau guau!
```


## Sobreescriptura de mètodes

La **sobreescriptura** de mètodes (o *override*) és la capacitat que té una *subclasse* de redefinir un mètode de la *classe base*. D'esta manera, la *subclasse* manté el mateix nom del mètode però pot canviar o adaptar el seu comportament específic.

En el següent exemple, la classe *`Gos`* sobreescriu el mètode *`fer_so()`* heretat de la *classe base*.

```python
class Animal:
    def fer_so(self):
        print("So genèric d'animal")

class Gos(Animal):
    def fer_so(self):
        print("guau, guau")

a = Animal()
g = Gos()

a.fer_so()		# So genèric d'animal
g.fer_so()		# guau, guau
```

El mètode de *`Gos`* sobreescriu el d'`Animal`. D'esta manera, quan s'executa:

```python
g.fer_so()
```

s'utilitza la versió definida en *`Gos`*, no la d'*`Animal`*.


## super()

Quan redefinim un mètode en una *subclasse*, de vegades volem reutilitzar part del comportament de la *classe base*. La funció **super()** permet accedir als **mètodes** de la **classe base** des d'una *subclasse*.


Un cas molt habitual és reutilitzar el constructor de la *classe base*.

Per exemple:

```python
class Persona:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat
```

```python
class Professor(Persona):
    def __init__(self, nom, edat, especialitat):
        super().__init__(nom, edat)
        self.especialitat = especialitat
```

```python
p = Professor("Marta", 35, "Informàtica")
print(p.nom)            # Marta
print(p.edat)           # 35                    
print(p.especialitat)   # Informàtica
```

Amb el següent codi:

```python
super().__init__(nom, edat)
```

estem cridant el constructor de la *clase base*. D'esta manera `Persona` inicialitzarà `nom` i `edat` i `Professor` inicialitza `especialitat`.

Per raons didàctiques, vegem que passa si el constructor de la classe `Persona` no crida el constructor de la classe `Persona`:

```python
class Professor(Persona):
    def __init__(self, nom, especialitat):
        self.especialitat = especialitat
```

En estes cas, saltarà un error semblant a:
```python
AttributeError: 'Professor' object has no attribute 'nom'
```

Quan en una *classe base* definim el mètode `__init__()` estem sobreescribint l'`__init__()` de la *classe base*.

En l'exemple, com no fem explícitament un `super().__init__(nom)`, el constructor de `Persona` mai s'arriba a executar i l'atribut `especialitat` no es crea.

***
**EXEMPLE**<br>

L’objectiu és que totes les *subclasses* compartisquen la mateixa «*interfície*» *`calcular_sou()`*, però cadascuna la implemente segons les seues regles.

```python title="Classe base"
class Empleat:
    def __init__(self, nom, sou_base):
        self.nom = nom
        self.sou_base = sou_base

    def calcular_sou(self):
        return self.sou_base
```

```python title="Subclasse 1"
class EmpleatFix(Empleat):
    pass
```

```python title="Subclasse 2"
class EmpleatPerHores(Empleat):
    def __init__(self, nom, sou_hora, hores):
        super().__init__(nom, 0)
        self.sou_hora = sou_hora
        self.hores = hores

    def calcular_sou(self):
        return self.sou_hora * self.hores
```

```python
e1 = EmpleatFix("Carles", 1500)
e2 = EmpleatPerHores("Aina", 12, 80)

print(e1.nom, e1.calcular_sou())			# Carles 1500
print(e2.nom, e2.calcular_sou())			# Aina 960
```

## Polimorfisme

En OOP, parlem de **polimorfisme** quan tenim diferents classes, normalment relacionades per herència, que compartixen el mateix mètode (mateix nom), però cada classe l'implementa de manera diferent. El **polimorfisme** apareix habitualment quan diverses subclasses redefinixen el mateix mètode.

### Sobreescriptura de mètodes (override)

La forma més habitual de **polimorfisme** és a mitjançant de la **sobreescriptura de mètodes**.

En el següent exemple, cridem el mateix mètode *`fer_so()`*, però el resultat depén de la classe real de l’objecte.

```python title="Classe base"
class Animal:
    def fer_so(self):
        print("So genèric d'animal")
```

```python title="Subclasses"
class Gos(Animal):
    def fer_so(self):
        print("Gua Guau!")

class Gat(Animal):
    def fer_so(self):
        print("Meu meu!")
```

```python
animals = [Gos(), Gat(), Gos()]

for a in animals:
    a.fer_so()

Bup bup!
Meu meu!
Bup bup!
```


El **polimorfisme** és especialment útil quan treballem amb col·leccions (llistes, tuples, etc.) d'objectes relacionats per herència.

Per exemple, una llista pot contindre diferents *subclasses* d’una mateixa *classe base*. Seguint amb l'exemple:

```python
llista = [Gos(), Gat(), Animal()]
```

El programa pot executar el mateix mètode per a tots, sense cap sentència condicional:

```python
for obj in llista:
    obj.fer_so()
```

Això evita codi com:

```python
if isinstance(obj, Gos):
    ...
elif isinstance(obj, Gat):
    ...
```

### Duck typing
En Python, el **polimorfisme** no depén necessàriament de la herència. Python seguix sovint una filosofia «Duck Typing» que diu: «Si camina com un ànec i sona com un ànec, és un ànec».

El que importa no és el tipus exacte de l’objecte, sinó si disposa dels mètodes necessaris.

Exemple:

```python
class Impressora:
    def imprimir(self):
        print("Imprimint document...")

class Pantalla:
    def imprimir(self):
        print("Mostrant en pantalla...")
```

Encara que *Impressora* i *Pantalla* no compartisquen cap herència, les dos tenen el mètode *imprimir()*. Per tant, podem fer:

```python
def executar_impressio(dispositiu):
    dispositiu.imprimir()

executar_impressio(Impressora())    # Imprimint document...
executar_impressio(Pantalla())      # Mostrant en pantalla...
```

## Classes abstractes i interfícies

### Concepte

Suposem que estem dissenyant un sistema de pagaments per a una botiga online. Podríem crear una *classe base* *`Pagament`* i fer servir un error de tipus *`NotImplementedError`* per avisar els desenvolupadors de que cal redefinir el mètode:

```python
class Pagament:
    def pagar(self, quantitat):
        raise NotImplementedError("Este mètode s'ha d'implementar en una subclasse.")

class PagamentTargeta(Pagament):
    def pagar(self, quantitat):
        print(f"Pagant {quantitat}€ amb targeta...")
```

Este enfocament té dos problemes de disseny:

* Podem instanciar la *classe base* encara que això no tinga sentit ja que un pagament genèric no es pot processar.

* Si un programador crea una *subclasse* *`PagamentBizum`* i s'oblida de programar el mètode *`pagar()`*, Python no protestarà fins i el programa fallarà en temps d'execució.

Per a evitar estos problemes s'utilitzem les **classes abstractes**.


Una **classe abstracta** és una classe que servix com a base per a altres classes, definix una estructura comuna i declara mètodes sense codi que han de ser implementats per les subclasses.

Normalment, no té sentit instanciar una **classe abstracta** ja que no te definit tot el codi. El seu objectiu és definir un «contracte», de manera que totes les subclasses han de proporcionar una implementació dels mètodes abstractes.

**EXEMPLE**<br>
Suposem la classe *`Figura`* que declara el mètode *`area()`* com abstracte (sense implementar).

```python
class Figura:
    def area(self):
        pass
```

Instanciar la classe anterior, encara que possible, no té cap sentit ja que el mètode *`area()`* no està implementat (`pass`).

```python
f = Figura()
print(f.area())     # Error
```

Un altre problema del codi anterior és que algú podria crear una subclasse i oblidar-se d’implementar *`area()`* i el programa fallaria en temps d’execució.

```python
class Rectangle(Figura):
    def __init__(self, ample, alt):
        self.ample = ample
        self.alt = alt
```
Ací *`Rectangle`* hereta *`area()`* però continua sense implementara. El programa no fallarà fins que intentem usar `area()`.


### ABC i @abstractmethod

Per a definir classe abstractes Python proporciona el mòdul de la biblioteca estàndard **ABC** (*Abstract Base Classes*).

Per a transformar una classe normal en abstracta hem de:

* Heretar de la classe '**ABC**.

* Marcar els mètodes abstractes amb el decorador **@abstractmethod**.

Una classe abstracta pot combinar mètodes abstractes i mètodes ja implementats.

**EXEMPLE**<br>
En el següent codi la classe *`Figura`* deriva d’**`ABC`**, el que indica que és un *classe abstracta*. El decorador *`@abstractmethod`* indica que *`area()`* és un mètode obligatori.

Ara, qualsevol subclasse de *`Figura`* esta obligada a implementar el mètode *'area()'*. Si intentarem instanciar *`Figura`* es llançarà un error del tipus:

```python
from abc import ABC, abstractmethod

class Figura(ABC):      # Classe abstracta

    @abstractmethod 
    def area(self):     # Mètode abstracte (sense codi)
        pass

    def descriure(self):  # Mètode normal amb implementació
        return f"Sóc una figura geomètrica i la meua àrea és {self.area()}"
```


```python
class Rectangle(Figura):
    def __init__(self, ample, alt):
        self.ample = ample
        self.alt = alt

    def area(self):
        return self.ample * self.alt

class Cercle(Figura):
    def __init__(self, radi):
        self.radi = radi

    def area(self):
        return 3.1416 * self.radi ** 2
```

```python
figures = [Rectangle(5, 3), Cercle(2)]

for f in figures:
    print(f.area())
15
12.5664
```

Si una subclasse no implementa area(), Python llançarà un error en el moment d'instanciar-la.

Per exemple:

```python
class Triangle(Figura):
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura

t = Triangle(3, 4)
TypeError: Can't instantiate abstract class Triangle with abstract method area
```

### Interfícies

En llenguatges de tipat fix com Java o C#, una interfície és una estructura que definix mètodes obligatoris, però sense implementació. En Python no existix la paraula reservada *interface*, però podem fer el mateix amb una *classe abstracta* que només tinga mètodes abstractes

Exemple:
```python title="Classe interfície"
from abc import ABC, abstractmethod

class Exportable(ABC):
    @abstractmethod
    def exportar(self):
        pass
```

Això actua com una interfície: qualsevol classe `Exportable` ha d’implementar `exportar()`.

**EXEMPLE**<br>
Suposem que volem exportar dades de diferents format com *json*, *csv* o *txt*.

```python  title="Classe interfície"
from abc import ABC, abstractmethod
import json

class Exportador(ABC):
    @abstractmethod
    def exportar(self, dades):
        pass
```

```python title="Subclasses"
class ExportadorJSON(Exportador):
    def exportar(self, dades):
        return json.dumps(dades)

class ExportadorTXT(Exportador):
def exportar(self, dades):
        linies = [f"{clau.capitalize()}: {valor}" for clau, valor in dades.items()]
        return "\n".join(linies)
```

```python
exportadors = [ExportadorJSON(), ExportadorTXT()]
dades = {"nom": "Carles", "edat": 18}

for e in exportadors:
    print(e.exportar(dades))

# {"nom": "Carles", "edat": 18}
# Nom: Carles
# Edat: 18
```
