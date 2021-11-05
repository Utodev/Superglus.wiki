NEWTEXT
NEWTEXT

Fuerza la perdida de cualquier frase que pudiera quedar en la línea de input. Se usa para prevenir a un jugador de seguir haciendo una orden compleja si falló en una anterior, como por ejemplo

```
COGER ESPADA Y MATAR ORCO
```

dado que atacar un orco sin la espada puede ser peligroso.

Es ejecutada de manera automática si el jugador concatena ordenes y de una de ellas el parser es incapaz de reconocer una sola palabra.

```
COGER ESPADA. BLLANDIR ESPDA. MATAR ORCO
```

Esto producirá:

```
Coges la espada.
```
No te entiendo prueba con otras palabras. (Notese que “blandir” está mal escrito y “espada” también”.