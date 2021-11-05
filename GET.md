GET [[objno]]

Si llevamos el objeto pues o en el inventario, el mensaje del sistema 25 (“Ya tengo _.”) sale, y las acciones NEWTEXT y DONE se ejecutan.

Si el objeto no esta en la localidad actual sale el mensaje del sistema 26 (“No hay uno de esos por aquí”) y se ejecutan NEWTEXT y DONE.

Si el peso tal de los objes llevados y puesto por el jugador excede del máximo que puede llevar (flag 52) entonces aparece el mensaje del sistema 43(“Eso pesa demasiado”), y se ejecutan NEWTEXT y DONE. Además cualquier acción DOALL es cancelada.

Si el jugador lleva el máximo numero de objetos que puede llevar (flag1 es mayor o igual que el flag 37) el mensaje “No puedo llevar mas cosas” aparece, y se ejecutan NEWTEXT y DONE. Además cualquier acción DOALL es cancelada.

En otro caso el objeto pasa a estar 'llevado', se incrementa el flag 1 en 1 y se muestra el mensaje del sistema 36 (“Coges _.”).