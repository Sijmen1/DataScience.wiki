# Begrippen:

Ipython= InterActive Python, jupyter is hier een voorbeeld van, dit geeft je de optie om code stap voor stap uit te voeren.

___
# Hoofdstuk 1

[link](https://jakevdp.github.io/PythonDataScienceHandbook/01.01-help-and-documentation.html)

## Waarom jupyter
Omdat het documentatie en foutvermelding tientallen keren makkelijker maakt voor mensen die data analyse doen.
## Ipython

Help functies in jupyter.

Help functie: Help(_Python_function_) of _python_function_?

voorbeelden van toepassing

> help(len)
>
>len?
>
> l.insert?(geeft object method)
>
>def blah()
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; """geeft blah"""
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; return blah
>
>blah? geeft dan je eigen aantekeningen terug dus(geeft blah)

len?? laat je de hele source code van je commando zien. Bij blah ?? zou het dus dit als resultaat teruggeven. 

>blah??
>
>def blah()
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; """geeft blah"""
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; return blah

Soms werkt dit niet omdat het blackbox is of in een andere taal wordt omgezet.

To see all available suggestion for an object: Object.\<tab\> als er nog maar een optie is dan autofilled hij: string.cou\<tab\> wordt string.count.

Aangeraden is om de hele eerste pagina door te lezen voor alle shortcuts in detail