
Para solucionar el bug de CHANCE y que un CHANCE 10 tenga unas posibilidades del 10%, un CHANCE 20 del 20% etc. hay que ir al fichero condacto.pgl, en la carpeta pgl de instalación de Superglús, y substituir la línea:

<code>
jle (:numero_aleatorio).l {0}.l 1
</code>

por

<code>
jlt (:numero_aleatorio).l {0}.l 1
</code>