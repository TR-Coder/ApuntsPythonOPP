# Control d’accés als atributs

En el tema anterior hem vist que l’encapsulació intenta evitar que l’estat intern d’un objecte es modifique de manera arbitrària.

Per exemple, si un atribut es modifica directament des de fora de la classe,
```python
compte._saldo = -1000
```

l’objecte podria quedar en un estat inconsistent.

Per este motiu, en OPP és habitual controlar l’accés als atributs mitjançant mètodes especials.


## Getters i setters

!!! Note "Getter i setter"
    Els **getters** i els **setters** són mètodes que s’utilitzen per accedir (*lectura*) i modificar (*escriptura*) els atributs d’un objecte d’una manera controlada.

La idea és que, per aplicar el concepte d’encapsulació, l’estat intern d’un objecte no s’ha de manipular directament des de fora de la classe.

En este sentit:

* Un **getter** permet llegir el valor d’un atribut.

* Un **setter** permet modificar el valor d’un atribut, normalment aplicant validacions o regles abans d’acceptar el canvi.


En molts llenguatges, per accedir a un atribut es fa a través de mètode explícits.

Per exemple, seria algun codi com:
```python
class Alumne:
    def __init__(self, nom):
        self.nom = nom

    def get_nom(self):
        return self.nom

    def set_nom(self, nom):
        self.nom = nom
```

En Python, la manera de definir **getters** i **setters** és mitjançant els següents decoradors:

- **`@property`**, per al *getter*.
  
- **`@atribut.setter`**, per al *setter*.

Això permet accedir als valors com si foren atributs normals, però mantenint el control intern propi de l’encapsulació.

## @property

El decorador **`@property`** permet convertir un mètode en una propietat, de manera que es puga utilitzar com si fora un atribut normal. Quan s’accedim a la propietat, Python executa internament el codi del mètode associat.

Per exemple. En este codi, *`__nom`* és un *atribut intern* a qué s'accedix a través del mètode *`nom()`*


```python
class Alumne:
    def __init__(self, nom):
        self.__nom = nom

    @property                   # getter
    def nom(self):
        return self.__nom
```


Fixem-nos que en:
```python
a = Alumne("Carles")
print(a.nom)
```

sembla que estem accedint a l'atribut *`a.nom`*, quan en realitat s'està executant *`a.nom()`*


## @atribut.setter

El següent codi permet modificar *`__nom`*, però si el valor és incorrecte, el programa llançarà una excepció.

```python
class Alumne:
    def __init__(self, nom):
        self.__nom = nom

    @property                   # getter
    def nom(self):
        return self.__nom

    @nom.setter                 # setter
    def nom(self, nou_nom):
        if nou_nom == "":
            raise ValueError("El nom no pot estar buit.")
        self.__nom = nou_nom

a = Alumne("Carles")
a.nom = "Maria"
print(a.nom)
```

En el codi anterior, quan fem:

```python
a.nom = "Maria"
```

no es modifica directament l'atribut intern, internament executa de manera automàtica el mètode setter:

```python
a.nom("Maria")
```

Com es veu, el setter actua com un filtre de seguretat abans de modificar l’*estat intern* de l’objecte.


## Propietats de només lectura

De vegades, volem que un atribut es puga consultar però no modificar. Per a fer una propietat de només lectura, definim el getter amb *`@property`*, però no definim el *setter*.

```python
class Alumne:
    def __init__(self, nom, dni):
        self.__nom = nom
        self.__dni = dni

    @property
    def dni(self):
        return self.__dni

a = Alumne("Carles", "12345678A")
print(a.dni)

a.dni = "99999999Z"         # ERROR, dni no té setter.
```

## Propietats calculades

Una propietat no necessita correspondre necessàriament a un atribut, pot ser un valor calculat a partir d’altres atributs.

**EXEMPLE**<br>
En el següent codi, *`adult`* no és una propietat, encara que es comporte com a tal, és un *propietat calculada*.

```python
class Persona:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat

    @property
    def adult(self)
        return self.edat >= 18

p = Persona("Maria", 17)
print(p.adult)              # False
```

## Exemple complet

```python
class CompteBancari:
    def __init__(self, titular, saldo_inicial=0):
        if saldo_inicial < 0:
            raise ValueError("El saldo inicial no pot ser negatiu.")

        self.titular = titular
        self.__saldo = saldo_inicial

    @property
    def saldo(self):
        return self.__saldo

    def ingressar(self, quantitat):
        if quantitat <= 0:
            raise ValueError("La quantitat ha de ser positiva.")
        self.__saldo += quantitat

    def retirar(self, quantitat):
        if quantitat <= 0:
            raise ValueError("La quantitat ha de ser positiva.")
        if quantitat > self.__saldo:
            raise ValueError("Saldo insuficient.")
        self.__saldo -= quantitat
```

```python
c = CompteBancari("Carles", 100)
print(c.saldo)      # 100

c.ingressar(50)
print(c.saldo)      # 150

c.retirar(30)
print(c.saldo)      # 120

c.saldo = 9999      # AttributeError: property 'saldo' of 'CompteBancari' object has no setter
```

## Relació entre el nom de la propietat i els decoradors

Normalment, el nom del *getter*, el *setter* i el de la *propietat interna* coincidixen perquè Python puga associar-los correctament, encara que no és obligatori.

En el següent exemple, fixem-nos amb la coincidència en el nom de les funcions *ff(self)*, *ff(self,x)* i el decorador *@ff.setter*. Si els noms no coincidixen, Python crearà una altra propietat diferent o produirà un comportament incorrecte. S'han posat estos noms poc comuns per qüestions didàtiques.

```python
class Base:
    def __init__(self, n):
        self.nom_ocult = n

    @property
    def ff(self):
        print('Dins getter')
        return self.nom_ocult

    @ff.setter
    def ff(self, x):
        print('Dins setter')
        self.nom_ocult = x

base = Base('ordinador')
print(base.ff)				# Dins getter	ordinador
base.ff = 'impressora'		# Dins setter
print(base.ff)				# Dins getter	impressora
```
