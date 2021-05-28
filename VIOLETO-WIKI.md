***

**TRIVIAL VIOLETOS**

***
>![](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/logo.png?raw=true)


* Un programa que forma un juego virtual de _trivial_ (formado por 3 estudiantes) para ponerte a prueba con preguntas de actualidad y cultura general, que te harán pasar un buen rato . Además , contarás con diversas categorías de preguntas que deberás de acertar para obtener los "violetos"  hasta reunirlos todos, obteniendo así un análisis general de inteligencia que te diga en qué categoría serías un prodigio.

***

**OBJETIVOS Y CREACIÓN**

***

* Creado en lenguaje de `programación "C"` a partir de "Dev++" , nuestro programa siempre ha tenido ciertos valores y objetivos que priman en nuestro producto:
>  Enseñar de la manera más dinámica y divertida posible a través de un juego virtual.
>  Entretener a personas de todas las edades : hijas e hijos , padres y madres , e incluso a los más mayores de la familia.
>  Inculcar valores como la competitividad y la rivalidad sana. 
>  Ejercitar la mente de toda persona dispuesta a dejarse llevar por la competición cognitiva.


***

**FUNCIONES VARIAS DEL PROGRAMA**

***

 1. **DIAGRAMA DE FLUJO GENERAL**.

      El diagrama de flujo que adjuntamos a continuación  representa el funcionamiento general y las diversas opciones que componen el programa `- 
      Trivial-Violetos-`.


  >![](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/DiagramaBuenoGITHUB.png)

***

 2. **MENÚ**.
  >La función `menú` da la bienvenida al usuario y muestra por pantalla las diversas opciones, lo que permite al jugador escoger una de estas para 
   continuar en el juego.

 * 1 > -_**Reglas del juego-R:**_ muestra las distintas reglas para seguir el juego correctamente.
 * 2 > -_**Inicio de la partida-I:**_ inicializa la partida.
 * 3 > -_**Salir del juego-S:**_ se cierra el juego con un "Hasta pronto" y con ello el regreso al menú principal.



     

>![imagen1](https://raw.githubusercontent.com/aigora/twIQ_2021-trivial-violetos/master/wiki_images/Imagen1.png)

Si el usuario escoge la opción de reglas:

>![imagen3](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/Imagen3.png?raw=true)

Si por lo contrario decide salir del programa:

>![imagen4](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/imagen4.PNG?raw=true)

***

3. **INICIO DE PARTIDA**.
 >Una vez el jugador escoja la opción de iniciar la partida, tendrá que escoger entre 2 opciones; 1-Registrarse o 2-Iniciar sesión, una vez realizada una 
  de estas opciones ha de introducir su nombre de usuario.
  Por consiguiente aparecerán por pantalla las 4 categorías posibles, y ha de elegir una de ellas para comenzar la partida:
 * ---> -_**Ciencias.**_
 * ---> -_**Deportes.**_ 
 * ---> -_**Entretenimiento.**_ 
 * ---> -_**Geografía e Historia.**_

>![imgen2](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/ini.PNG?raw=true)

4. **CATEGORÍAS**.
 >Trivial Violetos consta de 4  categorías, en dichas hay un total de 15 preguntas con 4 opciones de respuesta a elegir por el usuario.
  Se deberán de ir respondiendo una a una hasta llegar al final donde mostrará por pantalla el total de preguntas acertadas y por tanto los `VIOLETOS` 
  conseguidos al finalizar cada una de las categorías.

  * _**Ciencias.**_ Conjunto de conocimientos relacionados con las matemáticas, la física, la química, la biología y la geología y otras materias que 
       obedecen a leyes matemáticas y físicas.

>![ciencias](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/ciencias.PNG?raw=true)

  * _**Deportes.**_ Preguntas relacionadas con la actividad o ejercicio físico, sujeto a determinadas normas, en que se hace prueba, con o sin 
       competición, de habilidad, destreza o fuerza  física.

>![deportes](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/deportes.PNG?raw=true)

  * _**Entretenimiento.**_ Campo de preguntas que relaciona tanto el arte, como la moda y también por sí la actualidad.

>![entretenimiento](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/entretenimiento.PNG?raw=true)

  * _**Geografía e Historia.**_ Ciencia que estudia y describe la superficie de la Tierra en su aspecto físico, actual y natural, o como lugar habitado 
       por la humanidad, y la historia de nuestra humanidad.


***
    
4. **PUNTUACIÓN**.
 >Una vez el jugador ha terminado de responder las 15 preguntas que cualquier categoría, le saldrá a continuación su puntuación correspondiente por 
  cada pregunta acertada y por ello los VIOLETOS que ha conseguido en dicha categoría. Por consiguiente, pregunta al usuario que desea hacer si salir 
  del juego, iniciar otra partida o leer las reglas.

 >![puntuación](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/puntuaci%C3%B3n.PNG?raw=true)  


***

6. **COMPONENTES DEL PROGRAMA.C**.
   > El código del programa esta compuesto por numerosas librerías, estructuras, cadenas de texto, bucles, ficheros CSV, uso de la tabla ASCI, uso de 
     sonidos para aciertos, limpiar consola, fondo de color en la consola y en las letras, movimiento del banner de bienvenida del juego.

      * _**Librerías:**_

          * stdlib.h: La más conocida y comúnmente utilizada, es una biblioteca estándar del lenguaje de programación en C, contiene declaraciones de 
           funciones, las definiciones de macros, constantes y la definición de tipos usados por varias operaciones estándar de entrada y salida.

          * stdlib.h: Es el archivo de cabecera de la biblioteca estándar de propósito general del lenguaje de programación C. Contiene los prototipos de 
           funciones para gestión de memoria dinámica, ordenación, control de procesos y búsqueda.

          * string.h: archivo de la biblioteca estándar del lenguaje de programación en C ,contiene muchas funciones de manejo común de cadenas de 
           caracteres que trabajan con extensiones ASCII compatibles. Unas de las funciones utilizadas en el programa son: `strlen()`, `strcpy()`…

          * windows.h: es un archivo de cabecera específico de Windows para la programación en lenguaje C/C++ que contiene las declaraciones de todas las 
           funciones de la biblioteca Windows API, todas las macros utilizadas por los programadores de aplicaciones para Windows, y todas las 
           estructuras de datos utilizadas en gran cantidad de funciones y subsistemas. Utilizada para la aparición del color en el fondo de la consola 
           VIOLETA y para el color de texto en este caso BLANCO.

          * unistd.h: librería que contiene funciones para el manejo de directorios y archivos.

      * _**Ficheros CSV:**_

           Las siglas de un `CSV` vienen del inglés (comma-separated values) y significan valores separados por comas. Por ello un archivo CSV es un 
           archivo de texto que almacena los datos en forma de columnas, separadas por coma y las filas se distinguen por saltos de línea, haciendo una 
           tabla de filas y columnas.
           Un archivo CSV suele Identificarse con el programa Excel, el cual se basa en cuadrículas que conforman un atabla en filas y columnas. Lo más 
           común es leer archivos CSV desde Excel, ya que el programa identifica automáticamente los separadores y forma la tabla.
           Sirven normalmente para manejar una gran cantidad de datos en formato tabla e importar o exportar información de bases de datos, con ello 
           conseguimos representar la información de una manera más sencilla y concisa. Utilizados en las 4 categorías que componen este juego de 
           preguntas. 

           A continuación se adjunta la imagen del fichero de entretenimiento como ejemplo del uso que le hemos querido dar en la realización 
           del programa, siendo esta de gran ayuda para leer el fichero de una forma más sencilla y consecutiva.

           >![fichero](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/fichero.PNG?raw=true)

           También hemos usado un fichero denominado `datos.txt` para ir añadiendo información al fichero, en este caso usuarios.
           `FILE * pfichero` 

      * _**Color fondo de consola/texto:**_

           `System ()` es una función del lenguaje de programación C incluida en su biblioteca estándar, dentro de la cabecera `<stdlib. h>`. Es una 
           función que sirve para ejecutar subprocesos o comandos del sistema operativo. Para cambiar el color de consola y de texto se declara system 
           (“color nºnº”);  el primer número indica el color de fondo mientras que el segundo el color de texto, existe un número limitado de colores 
           recogidos en una tabla, en nuestro caso:

           ```C
           system (“color 57”); color de fondo:5 ---> MORADO, color de texto:7 ---> BLANCO.
           ```

      * _**Limpiar consola:**_

           Acción realizada con la función `system ()`, muy útil para deshacernos de lo anterior y que el usuario ya no vea por pantalla los datos 
           anteriores y así no causar ninguna confusión. Se utiliza como: `system (“cls”)`; cls es un parámetro que simboliza clear screen que 
           significa limpiar pantalla. 

      * _**Sonidos de acierto:**_

           Programados con un `\a` en el printf de pregunta correcta. Cada vez que el jugador acierte una pregunta de cualquier categoría sonará un 
           “pitido” para que el usuario ser percate de acertar una pregunta.

           ```C
           printf ("CORRECTA :) +1 VIOLETO \a\n");
           ```

      * _**Uso de la tabla ASCII:**_

           En el programa. C consta la utilización constante de la tabla ASCII, es cierto que hay caracteres que no están incluidos en el teclado por 
           ello para escribir bien ciertas palabras como aquellas que contienen acentos hacemos referencia a esta. Por ejemplo:
           La palabra categoría (tiene acento en la í), se escribiría sustituyendo la vocal con acento por `%c` (dentro de las “ “) ya que al ser un 
           letra es un char, seguidamente del número que le corresponda en la tabla ASCII:

           ```C
           printf (“Las distintas categor%as….\n”,161);
           ```
           
     * _**Banner de inicio:**_

          Para ofrecer una mejor experiencia de juego , se añadió una función que muestra en pantalla un `banner` que se desplaza apareciendo de 
          izquierda  a derecha hasta completar la línea, y a continuación comienza a eliminarse de nuevo desde el inicio de la línea hasta su 
          terminación. Respecto a su programación , se realizó un bucle con la función "for" en el que se codificó un aumento y una disminución de 
          caracteres de un extremo a otro y como sentencia se incorporó otra función llamada `usleep` que deja al programador controlar 
          la velocidad de este proceso al crear la función.


          >![banner](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/banner.PNG?raw=true)

     * _**Estructuras:**_

          Hemos utilizado dos estructuras, una de ellas `struct Jugador` para los nombres y contraseñas de los usuarios que se registren/inicien 
          sesión, y otra estructura `struct preguntas, typedef preguntas_t;` para las respuestas, preguntas y la correcta.


          >![estruturas](https://github.com/aigora/twIQ_2021-trivial-violetos/blob/master/wiki_images/estructuras.PNG?raw=true)
         