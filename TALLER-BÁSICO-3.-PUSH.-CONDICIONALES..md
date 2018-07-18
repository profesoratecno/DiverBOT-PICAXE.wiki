En este taller veremos el concepto de condicional en informática. El tipo de bloque que utiliza Blockly para realizar condicionales será la U tumbada como en el caso de los bucles, pero de color azul. El sistema de control puede preguntarse una condición y si se cumple que realice una acción con el bloque si/entonces (IF/THEN) o si se cumple que realice una acción y sino se cumple que realice otra con el bloque si/entonces/sino (IF/THEN/ELSE). Es importante saber que para que estos condicionales funcionen correctamente deben de encontrase dentro de bucles "por siempre", porque sino el programa se realizará la pregunta al principio de su ejecución y cuando pulsemos el botón se lo habrá dejado de preguntar, por eso el programa debe de estar preguntándose la condición constantemente, para que funcione correctamente.

![](https://github.com/profesoratecno/DiverBOT-PICAXE/blob/master/TB3_PUSH_Y_CONDICIONALES/TB3-CONDIONAL.jpg)

## Montaje circuito
**Material necesario:**

* 1 LED verde.
* 1 LED amarillo.
* 1 pulsador.  
* 2 resistencias 220 ohmios.
* 5 cables macho-macho (2 rojos, 1 verde y 2 azules).
![](https://github.com/profesoratecno/DiverBOT-PICAXE/blob/master/TB3_PUSH_Y_CONDICIONALES/TB3-PUSH-CircuitoBase.jpg)

## Programa

* Al presionar el botón encender LED verde y apagar LED amarillo.
* Al soltar el botón encender LED amarillo y apagar LED verde.


![](https://github.com/profesoratecno/DiverBOT-PICAXE/blob/cda92dc5053e53d850b7cc58488ad45e9a4bc1c7/TB3_PUSH_Y_CONDICIONALES/TB3-PUSH-Codigo.jpg)