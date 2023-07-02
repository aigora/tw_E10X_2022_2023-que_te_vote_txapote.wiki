Welcome to the tw_E10X_2022_2023-que_te_vote_txapote wiki!
1. **Introducción del trabajo**
Utilizacion de datos de la REE sobre los tipos de energia generados en los años 2021 y 2022 así como de la demanda de energía y las emisiones de Co2 en esos mismos años. Una vez escaneados estos datos y guardados en sus respectivos vectores, la implementación de funciones para comparar estos datos y realizar cálculos estadísticos como la la media el maximo y el minimo.
2. **Guía**
El programa consta de un Menú, el cual permite al usuario escoger varias opciones dependiendo de sus preferencias. Se divide en cuatro partes.
   1.-_Mostrar Resultados_: Esta opción le permite al usuario observar todos los cálculos realizados en el trabajo.
   2.-_Operaciones_: Esta opción permite al usuario escoger  un  que tipo de calculo estadístico para que realice el programa. Puede escoger e 
       entre 'Media', 'Máximo' y 'Mínimo'. Una vez escogida una de estas tres opciones se abrira un submenu que permitirá al usuario escoger respecto de 
       que información desea saber el cálculo estadístico: 1. Sobre El tipo de energía generada, 2. Sobre la demanda total de energía (en Gw/h) 3. Sobre 
       las emisiones de Co2 (en tCo2 eq.).
   3.-_Comparación de Datos_: Está opción permite al usuario obtener la diferencia de cada energía generada entre el mes de enero y el mes de diciembre.
   4.-_Salir del menú_. 
3. **Funciones implementadas:**
 El conjunto de funciones implementadas se divide en 3 bloques:
  1.- Lectura y escritura de datos: la función `void leer fichero(vectores de c/tipo de energía)` la empleamos para escanear toda la informacion del fichero "generacion_por_tecnologias_21_22" y almacenarla en 15 vectores, cada uno representa un tipo de energía, la energía generada por cada uno de ellos en los años 2021 y 2022 (cada componente del vector reprenta un mes). La funcón `void resultadosfichero ()`nos permitirá escribir todos los cálculos del programa de forma concisa y ordenada en un nuevo fichero (un bloc de notas). Esta función se utiliza en la parte 1 del Menu "Mostrar datos".
  2.- Operaciones: Se encuentran las funciones encargadas de hallar el máximo: `float maximo_energia_creada(float vector[], int num_elementos)`, `float maxim_emsiones_Co2(demanda mensual[], int Mes)`, `float max_demanda(demanda mensual[], int M)`. Estas funciones devuelven un  numero entero, el cual indica el mes en el cual se ha creado y demandado más energía y el mes en el cual se ha emitido mas Co2 respectivamente; el mínimo: `float minimo_energia_creada(float vector[], int num_elementos)`,`float min_emsiones_Co2(demanda mensual[], int Z)`,`float minim_demanda(demanda mensual[], int W)`: Estas funciones devuelven un  numero entero, el cual indica el mes en el cual se ha creado y demandado menos energía y el mes en el cual se ha emitido menos Co2 respectivamente; y promedio: `float PromedioEnergia(float energia[], int n)`,`float promedio_demanda(demanda mensual[], int K)`,`float prom_emsiones_Co2(demanda mensual[], int T)`, devuelve un numero decimal con el promedio de cada energía creada, el promedio de la energía demandada y el promedio de eemisiones de Co2 respectivamente.
   3.Comparación de datos: Para esta opción utilizamos las siguiente funcion: `float diferencia_energia(float vector[], int mes_inicio, int mes_fin)` la cual nos indica la diferencia de energía generada entre el mes de enero y diciembre en 2021 y 2022.
4. **Ficheros Utilizados**
A lo largo del programa se han utilizado dos ficheros diferentes. El primero "generacion_por_tecnologias_21_22" que contiene cada tipo de energía creada por meses en los años 2021 y 2021. y el segundo fichero cuya ruta de acceso es ""C:/Users/annar/OneDrive/Documents/results.txt", la cual es un bloc de notas en las que si el usuario así lo desea aparecerán todos los cálculos estadísticos del programa.

