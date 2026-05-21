# Mètodes estàtics i de classe

En Python, a més dels mètodes d’instància, existixen dos tipus de mètodes addicionals:

* **Mètodes estàtics** : *@staticmethod*

* **Mètodes de classe** : *@classmethod*

Un **mètode d’instància** rep *`self`* com a primer paràmetre i treballa amb l’estat d’un objecte concret. Un **mètode de classe** rep *`cls`* i treballa amb la pròpia classe i els seus atributs de classe. En canvi, un **mètode estàtic** no rep ni *`self`* ni *`cls`*, ja que no treballa directament ni amb l’objecte ni amb la classe.

## Mètodes estàtics

Un **mètode estàtic** és un mètode que està definit d’una classe per organització. Bàsicament, és una funció normal col·locada dins d’una classe perquè té sentit conceptualment que pertanga a eixa classe.

Un mètode estàtic no rep ni **`self`** ni **`cls`**, per la qual cosa no pot accedir ni a l’estat de l’objecte ni de la classe.

Per Exemple:

```python
class Calculadora:
    @staticmethod
    def sumar(a, b):
        return a + b
```

```python
print(Calculadora.sumar(3, 4))      # 7
```

Com es veu, *`sumar(a, b)`* no necessita accedir ni a atributs d’instància, ni a atributs de classe.

## Mètodes de classe

Els **mètodes d’instància** treballen amb l’estat d'un objecte concret. Els **mètodes de classe** treballen amb la classe mateixa.

Un **mètode de classe** rep com a primer paràmetre *`cls`*, que és una referència a la pròpia classe. Això li permet accedir als **atributs de classe**, cridar altres **mètodes de classe** i també crear instàncies de manera controlada mitjançant **constructors alternatius** (*factory methods*).

Per exemple:

```python
class Alumne:
    centre = "IES Example"      # Atribut de classe

    @classmethod
    def mostrar_centre(cls):
        print(f"Centre: {cls.centre}")

Alumne.mostrar_centre()		# Centre: IES Example
```

## Constructors alternatius: factories

Un dels usos més importants dels *mètodes de classe* és crear **constructors alternatius**, també anomenats *factory methods*.

**EXEMPLE**<br>
Crear un alumne a partir d’un text.

```python
class Alumne:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat

    @classmethod
    def from_string(cls, text):
        nom, edat = text.split(";")
        return cls(nom, int(edat))
```

```python
a = Alumne.from_string("Carles;18")
print(a.nom, a.edat)				# Carles 18
```


Fixem-nos que fem un *`return cls()`* i no un *`return Alumne()`*.

És important adonar-se que *`cls`* és la classe sobre la qual es crida el mètode, no necessàriament *`Alumne`*.

Això vol dir que: 

* Si cridem *`Alumne.from_string(...)`*, aleshores *`cls`* serà *Alumne*.

* Si cridem *`AlumneBecat.from_string(...)`*, aleshores *`cls`* serà *AlumneBecat*.

**EXEMPLE AMB HERÊNCIA**

```python
class Alumne:
    def __init__(self, nom, edat):
        self.nom = nom
        self.edat = edat

    @classmethod
    def from_string(cls, text):
        nom, edat = text.split(";")
        return cls(nom, int(edat))

class AlumneBecat(Alumne):
    pass
```

```python
a1 = Alumne.from_string("Carles;18")
a2 = AlumneBecat.from_string("Maria;19")

print(type(a1))		#  <class '__main__.Alumne'>
print(type(a2))		#  <class '__main__.AlumneBecat'>
```

Si férem:

```python
return Alumne(nom, int(edat))
```
tindrien que:

```python
print(type(a2))		#  <class '__main__.Alumne'>
```

I això és incorrecte, perquè hem cridat el mètode sobre *`AlumneBecat`*, però hem acabat creant un *`Alumne`*. 

Per això, en mètodes de classe, és molt important utilitzar *`cls(...)`* en lloc del nom explícit de la classe.

