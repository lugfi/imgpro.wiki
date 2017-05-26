# Estado
En desarrollo, hay que bajarlo del mundo de las ideas de un hondazo.

# Idea
## Procesamiento
Agarrar una imagen (foto de parcial), pasarla a HSV (tal vez), y obtener los clusters principales. Reemplazar cada cluster con su media. Algo como lo que hace el script que encontró Alexis pero que no pude hacer andar bien.

## Ajuste
Una vez que tengamos un algoritmos más o menos funcionado, hay que agarrar una muestra de N apuntes y procesarlos, guardando los parámetros que logran que se vea mejor. Luego entrenar una Red Neuronal Convolucional (o algo así) para que cada vez que alguien quiera procesar una imagen, busque a cual se parece más y la procese con esos parámetros.
