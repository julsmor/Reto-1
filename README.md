# Reto-1
Repositorio con los cinco puntos del reto 1 para programacion orientada a objetos de la universidad nacional de Colombia.\
01.\
El programa pide al usuario dos números y luego realiza con ellos las operaciones básicas: suma, resta, multiplicación y división. Para organizar el código, se definieron funciones que reciben los dos números como parámetros y muestran el resultado de cada operación. La función IntroducirNumeros() solicita los valores al usuario y, mediante variables globales, los hace accesibles al resto del programa. Finalmente, se llaman las funciones de operaciones para mostrar los resultados en pantalla.\
```python
def IntroducirNumeros ():
 global numeros1, numero2
numeros1 = int (input ( "Introduce el numero 1 : "))
numero2 = int (input ( "Introduce el numero 2 : "))

def sumar (a, b):
   print ("la suma de ",a," + ",b," = ",a +  b)
def restar (a, b):
     print ("la resta de ",a," - ",b," = ",a -  b)
def multiplicar (a, b):
     print ("la multiplicacion de ",a," * ",b," = ",a *  b)
def dividir (a, b):
     print ("la division de ",a," / ",b," = ",a /  b)

IntroducirNumeros()
sumar (numeros1, numero2)
restar (numeros1, numero2)
multiplicar (numeros1, numero2)
dividir (numeros1, numero2)
```
02.\
Este programa verifica si una frase es un palíndromo, es decir, que se lee igual al derecho y al revés. Para ello, primero la función normalizar() convierte el texto a minúsculas, elimina tildes y espacios para evitar que afecten la comparación. Luego, la función es_palindromo() recorre la frase desde los extremos hacia el centro, comparando los caracteres en posiciones opuestas. Si en algún punto no coinciden, devuelve False; si todas coinciden, devuelve True. De esta forma, se pueden reconocer palíndromos incluso con mayúsculas, tildes o espacios.
unicodedata.normalize permite quitar los acentos/tildes.\

```python
import unicodedata

def normalizar(texto: str) -> str:
    """
    Convierte a minúsculas, elimina tildes y espacios internos.
    """
    # Pasar a minúsculas
    texto = texto.lower()
    # Eliminar tildes
    texto = ''.join(
        c for c in unicodedata.normalize('NFD', texto)
        if unicodedata.category(c) != 'Mn'
    )
    # Eliminar espacios
    texto = texto.replace(" ", "")
    return texto

def es_palindromo(frase: str) -> bool:
    frase = normalizar(frase)
    
    izquierda = 0
    derecha = len(frase) - 1
    
    while izquierda < derecha:
        if frase[izquierda] != frase[derecha]:
            return False
        izquierda += 1
        derecha -= 1
    
    return True


# Ejemplos de uso
print(es_palindromo("oso"))                 # True
print(es_palindromo("Radar"))               # True
print(es_palindromo("Anilina"))             # True
print(es_palindromo("Anita lava la tina"))  # True
print(es_palindromo("Dábale arroz a la zorra el abad")) # True
print(es_palindromo("Python"))              # False
```

03.\
Este programa define la función filtrar_primos() que recibe una lista de números enteros y devuelve únicamente aquellos que son números primos. Para cada número mayor o igual a 2, se verifica si tiene divisores distintos de 1 y de sí mismo, probando desde 2 hasta la raíz cuadrada del número. Si no se encuentra ningún divisor, el número se considera primo y se agrega a la lista de resultados. Finalmente, la función retorna esa lista de primos. En el ejemplo dado, de la lista original solo se imprimen [2, 3, 5, 13, 17, 23].\
```python
ef filtrar_primos(lista):
    primos = []
    for numero in lista:
        if numero >= 2:  # Solo números mayores o iguales a 2 pueden ser primos
            es_primo = True
            for i in range(2, int(numero**0.5) + 1):
                if numero % i == 0:
                    es_primo = False
                    break
            if es_primo:
                primos.append(numero)
    return primos


# Ejemplo de uso:
numeros = [1, 2, 3, 4, 5, 10, 13, 15, 17, 20, 23]
print(filtrar_primos(numeros))
```

04.\
Este programa define la función mayor_suma_consecutivos(), que recibe una lista de enteros y retorna la mayor suma posible entre dos elementos consecutivos.
Primero se valida si la lista tiene al menos dos elementos; si no, se retorna None porque no se pueden formar pares. Se inicializa la variable mayor_suma con la suma de los dos primeros elementos. Luego, con un ciclo for, se recorren los pares consecutivos de la lista (lista[i] + lista[i+1]), comparando cada suma con la mayor registrada. si se encuentra una suma mayor, se actualiza mayor_suma. Finalmente, se devuelve el valor máximo encontrado.\
```python
def mayor_suma_consecutivos(lista):
    if len(lista) < 2:  # Caso base: no hay dos elementos para sumar
        return None
    
    mayor_suma = lista[0] + lista[1]  
    for i in range(1, len(lista) - 1):
        suma = lista[i] + lista[i + 1]
        if suma > mayor_suma:
            mayor_suma = suma
    return mayor_suma

# Ejemplos de uso:
print(mayor_suma_consecutivos([1, 5, 3, 9, 2]))   
print(mayor_suma_consecutivos([10, 20, 5, 6]))    
print(mayor_suma_consecutivos([7]))               
```

05.\
Este programa define la función mismos_caracteres(), que recibe una lista de palabras y devuelve únicamente aquellas que están formadas por los mismos caracteres (anagramas).Se usa un diccionario vistos para agrupar las palabras. Para cada palabra, se ordenan sus letras (sorted(palabra)) y se forma una clave, si la clave ya existe en el diccionario, se agrega la palabra al grupo correspondiente. Al final, se recorren los grupos: si un grupo tiene más de una palabra, se añade al resultado. La función retorna una lista con todas las palabras que tienen al menos un "compañero" con los mismos caracteres.\
```python
def mismos_caracteres(lista):
    resultado = []
    vistos = {}  # diccionario para agrupar por caracteres ordenados
    
    for palabra in lista:
        clave = "".join(sorted(palabra)) 
        if clave in vistos:
            vistos[clave].append(palabra)
        else:
            vistos[clave] = [palabra]
    

    for grupo in vistos.values():
        if len(grupo) > 1:
            resultado.extend(grupo)
    
    return resultado

# Ejemplo de uso
entrada = ["amor", "roma", "perro", "omar", "cosa", "saco", "sol", "los", "hola"]
print(mismos_caracteres(entrada))
```
