BEEP valor canal repeticiones

Reproduce el efecto de sonido cuyo identificador de recurso viene dado por el primer valor, en el canal indicado en el segundo valor, y lo repite las veces indicadas en el tercer valor.

* Los canales van de 1 a 16.

* Un numero de repeticiones igual a 0 indica que se deber repetir indefinidamente.

* En general se utilizarán indicadores de txtpaws para manejar esto, y así se utilizará:

```
#define snd pajaros.ogg 1000

BEEP pajaros.ogg 3 10
```