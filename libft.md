### Funciones libc
- [ft_isalpha](#ft_isalpha)
- [ft_isdigit](#ft_isdigit)
- [ft_isalnum](#ft_isalnum)
- [ft_isascii](#ft_isascii)
- [ft_isprint](#ft_isprint)
- [ft_strlen](#ft_strlen)
- [ft_memset](#ft_memset)

# ft_isalpha
```cpp
int ft_isalpha(int c)
```
La función `isalpha()` devuelve un valor distinto de cero si el carácter pasado como parámetro *int* es una letra alfabética (minúsculas o mayúsculas).

Si el carácter no es alfabético, la función `isalpha()` devuelve 0.

# ft_isdigit
```cpp
int ft_isdigit(int c)
```
La función `isdigit()` devuelve un valor distinto de cero si el carácter pasado como parámetro *int* es un carácter de dígito decimal (0 - 9).

Si el carácter no es un carácter de dígito decimal, la función `isdigit()` devuelve 0.

# ft_isalnum
```cpp
int ft_isalnum(int c)
```
La función `isalnum()` devuelve un valor distinto de cero si el carácter pasado como parámetro *int* es alfabético o un carácter de dígito decimal.

Si el carácter no es alfabético ni un carácter de dígito decimal, la funcaión `isalnum()` devuelve 0.

# ft_isascii
```cpp
int ft_isascii(int c)
```
La función `isascii()` devuelve un valor distinto de cero si el carácter pasado como parámetro *int* es un carácter ASCII entre 0 y 0177 octal, esto significa caracteres entre 0 y 127 decimal, todos los caracteres que se muestran cuando escribe el comando man ascii.

Si el carácter no es un carácter ASCII entre 0 y 0177 octal, la función `isascii()` devuelve 0.

# ft_isprint
```cpp
int ft_isprint(int c)
```
La función `isprint()` devuelve un valor distinto de cero si el carácter pasado como parámetro *int8 es un carácter de impresión.

Si el carácter no es un carácter de impresión, la función `isprint()` devuelve 0. Los caracteres de impresión son todos caracteres entre el decimal 32 y el decimal 126.

# ft_strlen
```cpp
size_t ft_strlen(const char *str)
```
La función `strlen()` devuelve el número de caracteres antes del carácter *NULL* (\0) de terminación de la cadena.

Si nuestra cadena es [abcde \ 0], strlen() regresará 5.

La cadena que pasamos como parámetro tiene la palabra clave ***const*** antes, esto significa que no podemos modificar esta cadena dentro de nuestra función, ya que es un valor constante.

El valor devuelto por strlen() es de tipo `size_t`, **¿qué es?** Dejame explicar.
>el tipo de datos `size_t` es un tipo que se utiliza para representar el tamaño de los objetos en bytes y, por lo tanto, el operador sizeof lo utiliza como tipo de retorno. Se garantiza que será lo suficientemente grande como para contener el tamaño del objeto más grande que el sistema host pueda manejar. Básicamente, el tamaño máximo permitido depende del compilador; si el compilador es de 32 bits, entonces es simplemente un typedef (es decir, un alias) para int sin firmar, pero si el compilador es de 64 bits, entonces sería un typedef para unsigned long long. El tipo de datos size_t nunca es negativo.

# ft_memset
```cpp
void *ft_memset(void *str, int c, size_t len)
```
La función `ft_memset()` establece cada byte del bloque de memoria apuntado por ***str*** con el valor ***c***, hasta alcanzar ***len*** bytes.

El valor de ***c*** se convertirá en un carácter sin signo, por lo que para establecer este valor en la cadena ***str***, tendremos que convertir la cadena ***str*** en un puntero a un carácter sin signo. Pero recuerda el valor devuelto, tenemos que devolver el primer parámetro de la función, la cadena void *str. Entonces, ¿cómo convertimos este parámetro sin cambiar el original? Piense en las variables temporales.

>Para construir esta función, tendremos que declarar una variable temporal, un carácter sin signo *. Luego haremos toda nuestra manipulación en este puntero, sin tocar la cadena void *str original.
