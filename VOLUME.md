VOLUME canal valor

Establece el volumen para un determinado canal de sonido. El valor indicado debe ser 65535 para volumen máximo (valor por defecto) y 0 para volumen nulo. Cualquier valor intermedio dará un volumen proporcional (por ejemplo 32768 es volumen medio).

Puede establecerse el volumen de un canal en cualquier momento, no es necesario que esté sonando algo, y ese volumen permanecerá hasta que se cambie, aunque se toquen distintos sonidos a través del mismo.

Importante: Poner el volumen de un canal a 0 no implica que la música o efecto que esté sonando en él deje de sonar a efectos de los condactos [[ISSOUND]] e [[ISNOTSOUND]]. Es decir, el sonido estará sonando, a volumen 0, pero sonando.