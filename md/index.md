# Programació orientada a objectes

[📄 Descarregar PDF](pdf/apunts.pdf){ .md-button .md-button--primary }

## Introducció

!!! Note "Programació orientada a objectes"
    La **programació orientada a objectes** (**O**bject-**O**riented **P**rogramming, ***OPP***) és un *paradigma de programació* que proposa una manera d’organitzar el codi basada en representar els elements d'un problema mitjançant **objectes**.

Un **objecte** és un element d’un programa que agrupa:

* **Dades** <br> Informació que descriu l’objecte.

* **Comportament** <br> Accions que l’objecte pot realitzar.

Esta manera de treballar i d’organitzar el codi és especialment útil quan es construïxen programes grans i complexos, perquè facilita la separació de responsabilitats, la reutilització de codi i el manteniment del programari.

Fins ara, hem estudiat el que s’anomena **programació estructurada**, on els programes s’organitzen com un conjunt de funcions que treballen sobre unes dades. Per exemple, podem tindre la informació sobre alumnes i un conjunt de funcions com *calcular_mitjana()*, *mostrar_dades()* o *afegir_nota()*, que operen sobre eixos alumnes.  

El problema és que, segons el programa creix, les dades i les funcions poden quedar disperses en diferents parts del codi. Això dificulta controlar què modifica cada element i garantir que el programa continue sent coherent.

En canvi, en l’**OOP** el programa s’organitza com una **col·lecció d’objectes** que:

* Guarden les seues pròpies dades.

* Disposen de **mètodes** que operen amb eixes dades.

Com es veu, un objecte agrupa dades i mètodes dins d'una mateixa estructura.

Este enfocament aporta una manera de programar més pròxima a com pensem molts problemes reals. No pensem només en *funcions*, sinó en *entitats* (alumnes, productes, comptes, usuaris, etc.) que tenen propietats i realitzen accions.

## Atributs i mètodes

Una **classe** és com una plantilla que definix:

* **Atributs** <br> *Dades* relacionades entre elles (*variables*)

* **Mètodes** <br> *Accions* que operen sobre eixes dades (*funcions*).

**EXEMPLE**<br>
Una classe *Alumne* pot estar definida per atributs com el seu *nom*, *edat*, *dni*, *assignatures* i les *notes* obtingudes. Per a consultar o modificar estos *atributs*, es fa a través de mètodes integrats en la pròpia classe, com per exemple *afegir_nota()* o *calcular_nota_final()*. Estos mètodes poden accedir directament els **atributs** de l’objecte i modificar-los.

!!! Note "Estat d'un objecte"
    L'**estat d’un objecte** és el conjunt de valors que tenen els seus atributs en un moment determinat de l’execució.

Com es veu, en OPP no parlem de _variables_ i _funcions_ com en la programació estructurada, sinó de:

* **Atributs** (propietats o característiques).

* **Mètodes** (accions o comportaments).

Els atributs i els mètodes, en conjunt, s’anomenen **membres d’una classe**.

## Instanciar

Seguint amb l'exemple, la classe *Alumne* és una definició genèrica que establix un conjunt d’*atributs*, que representen l’*estat* d'un *Alumne*, i un conjunt de *mètodes*, que representen el seu comportament.

A partir d’esta plantilla es poden crear casos particulars, els **objectes**.

D’esta manera, podem generar un alumne *Carles* i un altre *Maria*, i cadascun d’ells tindrà el seu propi estat independent de l’altre: el seu nom, la seua edat, el seu dni, les seues assignatures i les seues notes. Això significa que els canvis en l’alumne *Carles* no afecten *Maria*, i viceversa.

*Alumne* és una classe. *Carles* i *Maria* són **objectes** creats a partir de la classe *Alumne*.

!!! Note "Programació orientada a objectes"
    El procés de crear un objecte a partir d’una classe s’anomena **instanciar** la classe.

En el nostre exemple, *Carles* i *Maria* són **instàncies de la classe Alumne**.


