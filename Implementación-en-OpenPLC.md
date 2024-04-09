Para el desarrollo del código en OpenPLC se utilizó el diagrama previamente mencionado como guía. En primer lugar, se procedió a definir las variables, como se muestra en la imagen adjunta. Las primeras cinco variables están destinadas a la conexión con Arduino, y se definieron de la siguiente manera: los botones de inicio y parada como entradas digitales, el sensor de detección de cajas como entrada analógica, y los motores de cinta y rodillo como salidas digitales. Específicamente, sus respectivos pines son 2, 3, A0, 7 y 8.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/484e46ed9e030d2029c2cbeb5627563968ff59ae/media/OpenPLC_variables.png" width="550"/>
  <p>Figura 10. Lista de variables en OpenPLC.</p>
</div>

Además, es importante considerar que para realizar mediciones precisas de luz a través de la fotorresistencia, se llevaron a cabo pruebas para determinar los valores máximo y mínimo del sensor. Se estableció que el rango de medición oscilaba entre 0 y ±880. Durante las pruebas en el prototipo, se registró un valor analógico de 460, lo que representa aproximadamente el 50% de la capacidad del sensor cuando el LED no está tapado por la caja. En contraste, cuando el LED está tapado, la medición fue de aproximadamente ±45, equivalente al 5%.

Dado que la entrada analógica disponible está definida como tipo WORD, lo que corresponde a 16 bits, se estableció un rango de ±65000. Además, se determinó que si el sensor recibe una lectura por debajo del 5%, se interpreta como la presencia de una caja.

La información proviene del Video 3, el cual ofrece una explicación más detallada sobre el funcionamiento de las salidas analógicas en OpenPLC.

<div align="center">
  <img src="https://img.youtube.com/vi/uKUnO041c1A/hqdefault.jpg" width="350"/>
  <p>Video 3. Micro PLC ladder con Arduino UNO, Nano, Micro, Leonardo, Entradas Analógicas. Tomado de <a href="https://www.youtube.com/watch?v=uKUnO041c1A&t=256s">El Profe Zurco, 2023</a>.</p>
</div>

