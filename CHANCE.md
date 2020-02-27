### CHANCE porcentaje

Se cumple si el tanto por ciento es menor a un número del 0 al 99 obtenido aleatoriamente. De este modo un CHANCE 50 se cumplirá con una posibilidad del 50% (0-49), y un CHANCE 70 con un 70%(0-69) de posibilidades. Para posibilidades menores al 1% se pueden concatenar varios CHANCE, de modo que CHANCE 1 seguido de CHANCE 1 tendrá una posibilidad de producirse de 1/100 x 1/100 = 1/10000 = 0.0001 %, o por ejemplo CHANCE 50 seguido de CHANCE 1 será como 50/100 x 1/100 = 50 / 10000 = 5 / 1000 = 0,5%


Ejemplo:
<code>
TIRAR DADO
 AT lCasino
 CHANCE 10
 WRITELN "¡Has sacado un 7!. Doblas tu dinero."
 MUL fApuesta 2
 SUB fDinero fApuesta
 DONE
</code>
 


### Ver también 

* [[RANDOM]]
* [[RANDOMX]]