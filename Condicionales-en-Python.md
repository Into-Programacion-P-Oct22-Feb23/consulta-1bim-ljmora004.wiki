En Python existe tres tipos de sentencias condicionales; simples, compuestas y múltiples:

### Sentencias condicionales Simples:
Para las sentencias condicionales simples en Python siempre debemos usar la palabra reservada "if" seguida de la expresión lógica.          
La condición puede ser verdadera o falsa. En caso de que la condición sea verdadera se ejecutarán todas las instrucciones dentro del condicional, caso contrario esta simplemente finalizará (es importante señalar que las instrucciones deben estar identadas gracias al uso del tabulador). Para indicar que la condición finalizó simplemente se siguen escribiendo líneas de código fuera de la identación del condicional.

`if expresión lógica:`
 
`TAB Instrucciones a ejecutar`

### Sentencias condicionales compuestas:
Para las sentencias condicionales compuestas en Python también debemos usar la palabra reservada "if" seguida de la expresión lógica. Mediante el identado respectivo se escriben las instrucciones para el caso en la que la expresión sea verdadera, pero en el caso de que la expresión sea falsa se utilizará una nueva palabra reservada llamada "else" la cual se debe encontrar en el mismo nivel de identación que el if, luego mediante la respectiva identación se escribirán las líneas de código deseadas para esta rama. Al igual que las condicionales simples, para terminar la condición simplemente se escribe la siguiente línea de código a ejecutar en el programa fuera de la identación del condicional.

`if expresión lógica:`
 
`TAB Instrucciones a ejecutar`

`else:`
 
`TAB Instrucciones a ejecutar`

*Nunca se ejecutarán ambas ramas a la vez, solo una de ellas ya sea la rama de la condición verdadera o la rama de la condición falsa.


### Sentencias condicionales múltiples:
Las sentencias condicionales múltiples tienen como finalidad poder escoger entre más de dos condiciones dentro del if, para esto utilizaremos una nueva palabra reservada denominada **elif**. Al final la última condición corresponderá a un else.

`if expresión lógica:`
 
`TAB Instrucciones a ejecutar`

`elif:`
 
`TAB Instrucciones a ejecutar`

`else:`
 
`TAB Instrucciones a ejecutar`
