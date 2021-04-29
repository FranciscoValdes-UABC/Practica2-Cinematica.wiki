# Práctica 2 - Cinemática

### 1.- Encuentra las ecuaciones de la posición p(t), velocidad v(t) y aceleración a(t) instantáneas
para el problema de la figura 2.1.

Para lograr encontrar las ecuaciones tanto de p(t), v(t) y a(t) se comenzó desde la premisa de a = dv/at y se partió con la integral de la siguiente manera
![](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/c02c597bf26228a92c37bf22e13b5b5dde5cd99a/Fotos/20210428_190521.jpg)

Así obteniendo la ecuación de la velocidad, como acto siguiente, procedemos a hacer los mismos pasos ahora con la posición v = dp/dt, y sustituimos el valor de v por lo obtenido anteriormente.

![](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/c02c597bf26228a92c37bf22e13b5b5dde5cd99a/Fotos/20210428_190530.jpg)

De esta manera se obtienen las ecuaciones.

### 2.- Encuentra la caída de la posta vertical.

Para obtener la caída de la posta vertical calculamos el tiempo que se tardaría la posta el recorrer una distancia de 10 metros, con velocidad igual a 10 m/s. Sustituyendo los valores en la ecuación de posición de x obtenida anteriormente se obtiene un tiempo de 1 segundo, debido a que su posición inicial es de 0 y la aceleración en x igual es de 0.
Posteriormente se sustituyen los valores del tiempo igual a 1, aceleración igual a -9.81 debido a la gravedad y posición inicial igual a 5 debido a que en la implementación se posicionó en y igual a 5 la posta.

![](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/171d17b1eea56e89854bf07aa383dee5fd4a7514/Fotos/20210428_193532.jpg)

Como se obtuvo anteriormente la caída de la posta es de 4.905 debido a que la posición inicial de y es igual a 5, si le restamos la final, se obtiene la caída total.

### En la plataforma de diseño de videojuegos de tu elección, simula un videojuego en 2D en
donde la tarea sea disparar un rifle de postas en una feria en la cual el usuario indique la
distancia a la que se encuentra el objetivo y pueda escoger una velocidad inicial.

En un principio se declararon tres variables para la posición, velocidad y aceleración. Debido a que en Unity la posición utiliza el tipo de variable Vector2, se crearon de esta tipo. Con sus respectivos valores iniciales.

![](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/4ad3ccb4f9093055ad60a5546ecf3fec20b5d229/Fotos/1.png)

Para el cambio de posición se implementó un if que detecta el momento en el que el jugador realiza un clic, esto para comenzar el lazamiento de la posta.
Posteriormente se aplicó la formula de velocidad para y, debido a que en x es constante.
Con time = time + Time.deltaTime se obtiene el valor del tiempo transcurrido desde que se dio el clic, esto nos permite aplicar las formulas para la posición en las dos coordenadas.
Para finalizar se le asigna el vector de posición P al transform.position del objeto, que es su ubicación real dentro del juego.

![](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/4ad3ccb4f9093055ad60a5546ecf3fec20b5d229/Fotos/2.png)

A continuación se deja un video explicativo del funcionamiento de la práctica.

[Video](https://github.com/FranciscoValdes-UABC/Practica2-Cinematica/blob/4ad3ccb4f9093055ad60a5546ecf3fec20b5d229/Fotos/2021-04-28%2018-45-10.mp4)