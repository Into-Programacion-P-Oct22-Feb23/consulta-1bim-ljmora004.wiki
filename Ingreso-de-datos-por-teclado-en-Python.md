Para ingresar datos por teclado en Python, lo que primero que debemos hacer es declarar una variable a la cual le asignaremos el valor que ingresará el usuario. Para esto colocamos la palabra **input** y al lado pondremos paréntesis, en el caso que no escribamos nada entre el paréntesis, el usuario no sabrá a que le esta asignando un valor, por eso es importante colocar dentro de los paréntesis de input entre comillas la leyenda que ira guiando al usuario.

`nombre = input("Ingrese su nombre: ")`.

Cuando pedimos datos de entrada al usuario, ya sea que este ingrese palabras, números enteros, números decimales o números complejos; para Python todo esto son cadenas y por ello a la hora de pedir al usuario datos que no sean de tipo texto usaremos la palabra int para enteros, float para números decimales y complex para números complejos. Esto traducirá este dato de tipo cadena a lo que nosotros queramos respectivamente.

`numero = int(input("Ingrese un número entero: "))`

`numero = float(input("Ingrese un número decimal: "))`

`numero = complex(input("Ingrese un número complejo: "))`

*Es importante recordar que para imprimir las variables numéricas que pedimos por teclado no se pueden concatenar con un + a una leyenda ya que en Python eso solo se puede hacer con texto. Para eso puedes transformar la variable con un string() o poniendo una "," en vez de un "+".