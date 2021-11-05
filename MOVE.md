MOVE flagno

Esta es una acción muy potente diseñada para manipular [[PSIs]]. Permite que la SL actual se use para comprobar sobre la tabla de conexiones para la localidad dada en el flag indicado. Si se encuentra el verbo se cambia el valor del flag al de la localidad de destino, y se pasa al siguiente condacto. Si no se encuentra, o la localidad indicada no es válida, Superglús salta a la siguiente entrada. Puedes considerar que Superglús lleva a cabo las siguientes entradas imaginarias al salir de la tabla de respuestas si no hubo acción ejecutada.

```
_     _     
 MOVE     38     ;Intenta mover al jugador
 DESC            ;Describe la nueva localidad.

_     _     
 LT      33   14 ;palabra de movimiento?
 SYSMESS  7      ;"No puedo ir por ahí.."
 DONE

_     _    
 SYSMESS  8      ;"No puedo hacer eso"
```

Esta capacidad puede ser usada para dar a los personajes una movimiento aleatorio en direcciones válidas, cambiando el verbo de la SL actual a un valor aleatorio de palabra de movimiento y usando MOVE para decidir si el personaje puede o no ir en esa dirección.