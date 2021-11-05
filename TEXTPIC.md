TEXTPIC [[picno]] valor

Pinta un grafico en la ventana de texto.

El primer parámetro indica el numero de recurso, o el nombre del fichero si se usa txtpaws.

El segundo la alineación respecto al texto, estos son los valores posibles:

Arriba: 1 Abajo: 2 Center: 3 Margen derecha: 4 Margen izquierda: 5

Cualquier otro valor no es recomendable porque cada interprete puede decidir como ponerlo, o incluso no ponerlo o dar un error.

Es necesario (condicion de Glk) que la línea donde se vaya a escribir este vacía antes de escribir, haciendo un NEWLINE o simplemente asegurándonos de que ya se haya hecho antes o que la ventana este vacia, etc.

En caso contrario el gráfico no aparecerá.