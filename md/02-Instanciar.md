# Atributs de classe i d’instància

Una **classe** es definix amb la paraula reservada **class**, seguida del **nom de la classe**. Per convenció, els noms s’escriuen en *PascalCase*.

A continuació, definim la classe *`Alumne`*, sense atributs ni mètodes, i creem dos objectes, *`a1`* i *`a2`*, a partir d'ella.

```python
class Alumne:
    pass

a1 = Alumne()
a2 = Alumne()
```

La sentència:

```python
a1 = Alumne()
```

crea un objecte de tipus *`Alumne`* i guarda la referència a eixe objecte dins de la variable *`a1`*. De manera anàloga, *`a2`* fa referència a un altre objecte diferent i independent.


## Atributs d'instància

!!! Note "Atributs d'instància"
    Els **atributs d’instància** són variables que pertanyen a un **objecte** concret. Cada objecte manté els seus propis atributs i, per tant, el seu propi estat.

En el següent exemple, creem els atributs *`nom`* i *`edat`* directament sobre l’objecte *`a1`*.

```python
a1.nom = "Carles"
a1.edat = 18

print(a1.nom)           # Carles
print(a1.edat)          # 18
```

Tot i que Python permet crear atributs «sobre la marxa», esta no és la forma habitual de treballar. Normalment, els atributs es definixen i es modifiquen des de mètodes de la pròpia classe, de manera més controlada i organitzada.


## Mètodes d'instància

!!! Note "Mètode d'instància"
    Els **mètodes d’instància** són funcions definides dins d’una classe que treballen sobre un objecte concret. Estos *mètodes* poden accedir als *atributs* de l’*objecte* i modificar el seu *estat intern*, és a dir, els valors dels seus *atributs*. 

Quan definim un **mètode d’instància**, el primer paràmetre ha de ser sempre **`self`**.

```python
class Alumne:
    def saludar(self):
        print("Hola")
```

Els paràmetre **`self`** és una referència a l’objecte que executa el mètode.

Per exemple, si fem:
```python
a1.saludar()
```

internament Python executa una cosa equivalent a:

```python
Alumne.saludar(a1)
```

En este cas:

* **`a1`** és l’objecte que executa el mètode *`saludar`*.
  
* Python passa automàticament **`a1`** com a primer argument.
  
* Dins del mètode, `self` fa referència a **`a1`**.



## Crear i modificar atributs amb mètodes

El més habitual és crear i modificar els atributs des de mètodes de la classe.

```python
class Alumne:
    def assignar_dades(self, nom, edat):
        self.nom = nom
        self.edat = edat

    def presentar(self):
        print(f"Em dic {self.nom} i tinc {self.edat} anys.")
```

En este exemple:
* *`assignar_dades()`* crea o modifica els atributs *`nom`* i *`edat`*.
* *`presentar()`* accedix a eixos atributs per a mostrar informació de l’objecte.

Ara podem crear objectes i treballar amb ells:

```python
a1 = Alumne()
a1.assignar_dades("Carles", 18)
a1.presentar()          # Em dic Carles i tinc 18 anys.

a2 = Alumne()
a2.assignar_dades("Maria", 19)
a2.presentar()          # Em dic Maria i tinc 19 anys.
```

D’esta manera,  quan fem:
```python
a1.assignar_dades("Carles", 18)
```

Python interpreta internament:

```python
Alumne.assignar_dades(a1, "Carles", 18)
```

i assigna:

```python
self = a1
nom = "Carles"
edat = 18
```

De manera anàloga:
```python
a2.assignar_dades("Maria", 19)
```

equival a:

```python
Alumne.assignar_dades(a2, "Maria", 19)
```

i, per tant:

```python
self = a2
nom = "Maria"
edat = 19
```


!!! warning "Atenció"
    Si dins d’un mètode no usem **`self`**, estem creant una *variable local*, l’àmbit de la qual és només el propi mètode.

En el següent exemple, la variable *`x`* només existix dins del mètode *`metode()`* i desapareix quan este finalitza.

```python
class Exemple:
    def metode(self):
        x = 10
```

## Constructor `__init__()`

En l’exemple anterior hem utilitzat el mètode *`assignar_dades()`* per a crear i inicialitzar els atributs de l'objecte.

Com que esta operació és necessària en la majoria de classes, Python incorpora un mètode especial anomenat **constructor**, definit amb el nom **`__init__()`**.

!!! Note "Constructor __init__()"
    El mètode `__init__()` s’executa automàticament cada vegada que es crea un objecte d'una classe i s'encarrega d’inicialitzar l’objecte quan es crea una nova instància.


Per exemple:

```python
class Alumne:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat

a1 = Alumne("Carles", 18)
a2 = Alumne("Maria", 19)
```

Quan executem:

```python
a1 = Alumne("Carles", 18)
```

Python crea primer un nou objecte de tipus *`Alumne`* i, immediatament després, executa:

```python
Alumne.__init__(a1, "Carles", 18)       # self=a1, nom='Carles', edat=18
```

En el codi anterior:

* *`nom`* i *`edat`* són variables locals del mètode.

* *`self.nom`* i *`self.edat`* són atributs de l’objecte.


El mètode *`__init__()`* té diverses característiques que cal recordar:

* És un mètode especial que s’executa automàticament quan es crea una instància.

* És opcional. Una classe pot no definir-lo.

* El seu objectiu principal és inicialitzar l’estat de l’objecte.

* Sempre retorna implícitament *`None`*. No pot retornar altres tipus de dada.


## Relació entre paràmetres i atributs

És habitual que els noms dels paràmetres coincidisquen amb els noms dels atributs:

```python
class Alumne:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat
```

Esta convenció facilita la lectura del codi perquè deixa clara la relació entre les dades rebudes i els atributs creats.

No obstant això, els noms dels paràmetres podrien ser diferents:

```python
class Alumne:
    def __init__(self, parametre_1, parametre_2):
        self.nom = parametre_1
        self.edat = parametre_2
```

## Constructors amb valors per defecte

El mètode *`__init__()`* és un mètode normal i, per tant, pot utilitzar paràmetres amb valors per defecte:

```python
class Alumne:
    def __init__(self, nom, edat, nota=0):
        self.nom = nom
        self.edat = edat
        self.nota = nota

a1 = Alumne("Carles", 18)          # nota = 0
a2 = Alumne("Maria", 19, 8.5)      # nota = 8.5
```


Ara bé, tot i que este codi funciona exactament igual, resulta menys expressiu i més difícil de llegir


## Validació d'atributs

El constructor és també un lloc ideal per validar dades i assegurar-nos que els objectes es creen en un estat correcte i coherent.

Per exemple, podem impedir que un alumne tinga un nom buit o una edat negativa:

```python
class Alumne:
    def __init__(self, nom, edat):
        if nom == '':
            raise ValueError('El nom no pot estar buit.')

        if edat < 0:
            raise ValueError("L'edat no pot ser negativa.")

        self.nom = nom
        self.edat = edat
        self.notes = []

    def afegir_nota(self, nota):
        if nota < 0 or nota > 10:
            raise ValueError("La nota ha d'estar entre 0 i 10.")

        self.notes.append(nota)

    def calcular_mitjana(self):
        if len(self.notes) == 0:
            return 0

        return sum(self.notes) / len(self.notes)

    def mostrar_info(self):
        mitjana = self.calcular_mitjana()
        print(f"Alumne: {self.nom}, Edat: {self.edat} anys, Mitjana: {mitjana:.2f}")
```

## Atributs de classe

!!! Note "Atributs de classe"
    Els *`atributs de classe`* pertanyen a la classe mateixa i són compartits per totes les instàncies. Es definixen directament dins de la classe, però fora del constructor i de qualsevol mètode.

Per exemple:
```python
class Alumne:
centre = "IES Ramón Cid"
```

En este exemple, *`centre`* és un atribut de classe i existix una única còpia compartida per tots els objectes.


Els atributs de classe solen utilitzar-se per a:
* Dades comunes a totes les instàncies.
* Constants relacionades amb la classe.
* Comptadors o configuracions globals del tipus d’objecte.


**EXEMPLE**<br>
L'exemple següent combina atributs de classe i d’instància.

```python
class Alumne:
    centre = "IES Example"

    def __init__(self, nom):
        self.nom = nom


a1 = Alumne("Carles")
a2 = Alumne("Maria")
```

En este codi:
* *`centre`* és compartit per tots els alumnes.
* *`nom`* és independent per a cada objecte.

**Accés als atributs d'instància**:
```python
print(a1.nom)			# Carles
print(a2.nom)			# Maria
```

**Accés als atribut de classe a través dels objectes**:
```python
print(a1.centre)		# IES Ramón Cid
print(a2.centre)		# IES Ramón Cid
```

Encara que podem accedir a un atribut de classe des d’un objecte, conceptualment l’atribut continua pertanyent a la classe.

**Accés als atributs de classe des de la classe**:
```python
print(Alumne.center)		# IES Ramón Cid
```


**EXEMPLE**<br>
Un ús habitual dels atributs de classe és mantindre informació compartida per totes les instàncies.

```python title="Comptador d'instàncies"
class Alumne:
    total_alumnes = 0

    def __init__(self, nom):
        self.nom = nom
        Alumne.total_alumnes += 1


a1 = Alumne("Carles")
a2 = Alumne("Maria")
a3 = Alumne("Aina")

print(Alumne.total_alumnes)		# 3
```

Cada vegada que es crea un objecte,

```python
Alumne.total_alumnes += 1
```

incrementa el valor compartit de la classe.


Fixem-nos que estem modificant l'atribut amb:

```python
Alumne.total_alumnes
```

i no amb:

```python
self.total_alumnes
```

Això és així perquè el comptador pertany a la classe i ha de ser compartit per totes les instàncies.

## Shadowing

En Python, podem llegir un *atribut de classe* tant des de la classe com des d’un objecte:

```python
print(Alumne.total_alumnes)
print(a1.total_alumnes)
```

Quan Python busca un atribut en un objecte:

* Primer busca si existix com a *atribut d’instància*.

* Si no el troba, busca en la classe.

Per esta raó *`a1.total_alumnes`* funciona, encara que l’atribut pertanga a la classe.

Si intentem modificar-lo des d’un objecte,

```python
a1.total_alumnes = 99
```

no estem modificant l’*atribut de classe*, sinó que estem creant un nou *atribut d’instància* dins d'*'a1'* 

Este nou atribut «tapa» o fa ombra (*shadowing*) a l’*atribut de classe*.

```python
a1.total_alumnes = 100       # Crea un atribut d'instància
print(a1.total_alumnes)      # 100 (atribut d'instància)
print(a2.total_alumnes)      # 2   (atribut de classe)
print(Alumne.total_alumnes)  # 2   (atribut de classe)
```

## Errors comuns

 **Oblidar `self` en crear els atributs d’instància**

```python
class Base:
  n = 0					# Atribut de classe
  def __init__(self):
    n = 2				# Variable local a __init__() ja que no hem utilitzat self.n

b = Base()
Base.n	                # 0  Accés a l'atribut de classe n
b.n                     # 0	 No es pot accedir a n d'__init__() ja que és una variable local, accedirem a l'atribut de classe n
```

```python
class Base:
  n = 0					# Atribut de classe
  def __init__(self):
    self.n = 2			# Atribut d'instància

b = Base()
Base.n			        # 0	 Accés a l'atribut de classe n
b.n				        # 2	 Accés a l'atribut d'instància n
```

**Utilitzar una atribut d'instància abans de crear-lo**

```python
class Base:
  n = 9					# Atribut de classe
  def __init__(self):
    print(self.n)		# Com no hi ha atribut d'instància n mira si hi ha atribut de classe n.

b = Base()		        # 9
```

```python
class Base:
  def __init__(self):
    self.n = self.n + 1     # ERROR, intentem un self.n abans que existica.
                            # AttributeError: 'Base' object has no attribute 'n'
b = Base()
```

```python
class Base:
  n = 9					    # Atribut de classe
  def __init__(self):
    self.n = self.n + 1     # ERROR, intentem un self.n abans que existica.

b1 = Base()
Base.n			            # 9
b1.n			            # 10

b2 = Base()
Base.n			            # 9
b2.n			            # 10
```
