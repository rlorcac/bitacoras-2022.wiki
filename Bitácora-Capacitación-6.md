Esta semana la capacitación trató sobre autonomía.

Durante el tiempo del desafío práctico logramos completar el de la semana pasada y el actual, con lo que logramos ponernos al día.

Para el [desafío de la semana pasada](https://github.com/rlorcac/desafios_2022/blob/main/src/clase5.py) no logramos obtener una distancia directa desde el mundo real, aunque sí logramos obtener una función que es creciente respecto a la distancia real, esto es, que mientras más lejos se encuentra el pato, mayor es el valor de la función (en unidades arbitrarias no-lineales). Este resultado se podría mejorar a través del procesamiento de la imagen, pues depende de las dimensiones del `bounding_rectangle`, y este tiende a sobreestimar el tamaño del pato (encierra más que sólo el pato).

Para el [desafío de la semana actual](https://github.com/rlorcac/desafios_2022/blob/main/src/clase6.py) utilizamos el resultado del anterior para activar un freno de emergencia al detectar un pato a cierta distancia, el que sólo permite retroceder el duckiebot, no girar ni avanzar. Basamos el script de control en el [resultado de la capacitación 3](https://github.com/rlorcac/desafios_2022/blob/main/src/clase3.py). Tuvimos unos pequeños inconvenientes pues utilizamos dos scripts distintos que trataban de iniciar nodos con el mismo nombre.

Además, creé una [branch nueva](https://github.com/rlorcac/desafios_2022/tree/rai-remote/src) para refactorizar el código desde ahora.