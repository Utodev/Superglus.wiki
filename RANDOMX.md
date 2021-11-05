RANDOMX flagno valor

Introduce un número aleatorio entre 0 y valor-1 en el flag indicado. Si valor es un número negativo introduce un valor entre value + 1.

Si value es 0 introduce un valor aleatorio en todo el rango de los numeros enteros de 32 bits, valores negativos incluidos, es decir: de –2.147.483.648 a 2.147.483.647.

Su uso más normal es con un valor positivo en aquellos casos en que la condición CHANCE se hace insuficiente y se requiere algo más de programación, pero no queremos un valor entre 1 y 100 como nos ofrece RANDOM, sino en otro rango.