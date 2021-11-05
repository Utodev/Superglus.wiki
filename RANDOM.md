RANDOM [[flagno]]

El flag indicado pasa a tener un valor aleatorio entre 1 y 100. Esto puede ser útil para tomar decisiones aleatorias de una manera mas flexible que con la condición CHANCE.

Ejemplo:
```
DISPARAR ESCOPETA
 AT lFeriante
 RANDOM fAzar
 GT fAzar 80
 WRITELN "Le has dado a la diana. Otro punto más."
 PLUS fPuntos 1
 DONE
```