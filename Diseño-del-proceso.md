# Tabla de contenido
1. [Revisión de trabajos similares](#revisión-de-trabajos-similares)
1. [Diseño de la solución](#diseño-de-la-solución)

***

# Revisión de trabajos similares

Para diseñar este proyecto, resultó fundamental comprender el proceso en detalle, lo que nos condujo a investigar diversos métodos utilizados en industrias similares. Inicialmente, consideramos la viabilidad de emplear un pistón neumático para sellar la caja al detectar su paso, conocido como líneas de etiquetado por presión, tal como se puede ver en el Video 1. Sin embargo, esta opción resultó inviable debido al requisito específico de utilizar una etiqueta, no solo para codificación. Además, el uso de un pistón planteaba desafíos adicionales en términos de aprendizaje y costos, ya que estos dispositivos suelen ser costosos y están diseñados principalmente para aplicaciones industriales, lo que los hace menos adecuados para el prototipado.

<div align="center">
  <img src="https://img.youtube.com/vi/1EQ9K8eXPlE/hqdefault.jpg" width="350"/>
  <p>Video 1. Proceso para transportar y etiquetar cajas con PLC. Tomado de <a href="https://www.youtube.com/watch?v=1EQ9K8eXPlE">Neheyler Mecatrónico, 2021</a>.</p>
</div>

Teniendo en cuenta lo anterior, exploramos otros tipos de líneas de etiquetado, entre los que encontramos el tipo de arrastre. Este tipo de máquinas nos llamó la atención debido a su funcionamiento relativamente más sencillo en comparación con las líneas de presión. En este caso, se aprovecha la fuerza con la que la caja avanza sobre la cinta transportadora para activar el motor de un rodillo al pasar por debajo de este, lo que expone una de las etiquetas. Posteriormente, la caja continúa su trayectoria llevándose consigo la etiqueta. Además, se puede incorporar una brocha que ejerza una presión muy ligera en la zona donde se adhiere la etiqueta para asegurar una correcta fijación. Este proceso se puede observar con mayor claridad en los Videos 2 y 3.

<div align="center">
  <img src="https://img.youtube.com/vi/TqUgsG_jSrc/hqdefault.jpg" width="350"/>
  <p>Video 2. Etiquetado automático a todo color lateral y superior para embalajes. Tomado de <a href="https://www.youtube.com/watch?v=TqUgsG_jSrc">CBM Asistencia Técnica, 2021</a>.</p>
</div>

<div align="center">
  <img src="https://img.youtube.com/vi/tdUS7Qt5Fpw/hqdefault.jpg" width="350"/>
  <p>Video 3. Etiquetado alta producción. Tomado de <a href="https://www.youtube.com/watch?v=tdUS7Qt5Fpw">EARIS - Packing & Sorting, 2022</a>.</p>
</div>

Con base a lo expuesto anteriormente, se buscara implementar un sistema en el cual la cinta transportadora funcione de manera continua, sin detenerse en ningún momento. En algún punto de esta cinta, se ubicará un sensor encargado de detectar cuándo la caja se encuentra próxima al rodillo. En ese momento, un servomotor entrará en acción. Al activarse, el papel que sostiene las etiquetas en el rollo se desplazará, exponiendo la etiqueta. La caja pasará y, gracias a su fuerza, la etiqueta se adherirá a ella. Posteriormente, una brocha ejercerá presión sobre la etiqueta para asegurar una fijación adecuada. Con este procedimiento, se concluye el proceso.

# Diseño de la solución

Una vez comprendimos el funcionamiento de estos sistemas, diseñamos esquemas para las máquinas correspondientes, lo que resultó en el siguiente boceto, representado en la Figura 3. Decidimos emplear dos servomotores: uno para desplazar un engranaje mediante un tornillo sin fin vertical, el cual a su vez movería un rodillo encargado de impulsar la cinta transportadora cada vez que se activara el servomotor; y otro servomotor para girar directamente un rodillo, que enrollaría el papel de la cinta, exponiendo las etiquetas para que al pasar la caja, esta sea recogida. Además, como se mencionó en la fase de revisión de trabajos previos, se instalaría una brocha fija para presionar la etiqueta una vez adherida a la caja, garantizando una fijación adecuada. Respecto al funcionamiento, el motor de la cinta permanecería encendido continuamente, mientras que el motor del rodillo se activaría solo al pasar la caja por un sensor de movimiento o infrarrojo.  Este diseño resulta simple pero funcional y eficaz.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/a3a85ada6ffb13b663a4433a8bc93ae2404a9bf1/media/dise%C3%B1o/1.png" width="350"/>
  <p>Figura 3. Boceto inicial del diseño para el prototipo funcional.</p>
</div>

A partir del diseño, se han identificado las variables del proceso, las cuales se han organizado en una tabla para su posterior implementación tanto en la simulación como en el prototipo. Como se puede apreciar en la tabla, una de nuestras entradas es un valor numérico, ya que el sensor a utilizar proporcionará una salida analógica. Esta salida se utilizará para determinar qué valor de salida indica que la caja está siendo detectada por el sensor.

Nombre | Clase | Tipo | Descripción
-- | -- | -- | --
boton_inicio | Entrada | BOOL | Botón de inicio del proceso
boton_parada | Entrada | BOOL | Botón de parada de emergencia
sensor_caja | Entrada | INT | Sensor de detección de cajas
motor_cinta | Salida | BOOL | Motor de la cinta transportadora
motor_rodillo | Salida | BOOL | Motor del rodillo que enrolla el papel de la cinta

## Diseño del diagrama

Para iniciar el diseño del diagrama del sistema, se procedió a implementar los botones de inicio y detención. En este escenario, era necesario que al presionar el botón de inicio, el sistema se activara sin requerir una presión constante y se detuviera únicamente al presionar el botón de parada.
Como se puede observar, al presionar el botón de inicio y no estar oprimido el botón de parada, se activa el auxiliar_inicio. Esta variable se mantiene en funcionamiento mientras el sistema esté activado.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%201.png" width="550"/>
  <p>Figura 4. Diagrama del inicio del sistema.</p>
</div>

En la siguiente fase, se procedió a verificar el correcto funcionamiento del sensor de luz. Para ello, se ha implementó un bloque de comparación que define que el valor obtenido del sensor debe ser mayor que 0.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%202.png" width="550"/>
  <p>Figura 5. Diagrama de la comprobación del sensor.</p>
</div>

Posteriormente, se llevó a cabo la verificación de si el sensor está tapado por una caja.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%203.png" width="550"/>
  <p>Figura 6. Diagrama de deteccion de la caja.</p>
</div>

Luego, al comprobar que el sensor esta conectado y esta siendo tapado se activa la variable del sensor.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%204.png" width="550"/>
  <p>Figura 7. Diagrama de la activación del sensor.</p>
</div>


Además, se especifica que cuando la variable auxiliar_inicio está activa, es decir, mientras el sistema esté en funcionamiento, se activará el motor de la cinta transportadora.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%205.png" width="550"/>
  <p>Figura 8. Diagrama de la activación de motor de cinta transportadora.</p>
</div>

Finalmente, se hace referencia a la situación en la que se establece que si el sistema está activo y el sensor se activa, entonces se pone en marcha el motor del rodillo durante un período de tiempo determinado.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/f8616a53c4bee71b0bb3fd28c80dfa1b843375f6/codesys/media/Diagrama%20parte%206.png" width="550"/>
  <p>Figura 9. Diagrama de la activación de motor del rodillo.</p>
</div>