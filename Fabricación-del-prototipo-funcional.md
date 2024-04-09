La fabricación del prototipo funcional se abordó inicialmente con el objetivo de lograr un funcionamiento manual, es decir, mediante el empleo de botones en lugar de sensores. Este enfoque primario permitió dedicar nuestra atención exclusivamente a garantizar su funcionamiento adecuado. Posteriormente, dirigimos nuestros esfuerzos hacia la integración con el Arduino Uno y la implementación de los sensores correspondientes.

Para la construcción del prototipo funcional, se procedió a adquirir diversos elementos necesarios. Entre estos, se incluyen un pliego de foam para la confección de la cinta transportadora, engranajes destinados a controlar la velocidad de los motores de manera más precisa, poleas para gestionar la fuerza ejercida por los motores, un rollo de etiquetas utilizado para llevar a cabo pruebas, cubos livianos de madera destinados a simular cajas, una fotoresistencia con LEDs incorporados, así como numerosas piezas de madera de balsa debido a su ligereza y flexibilidad, entre otros materiales esenciales. Estos elementos se pueden apreciar detalladamente en la imagen adjunta.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/359f73c45167fca7d921f7d5c038d0c9ad0a677d/media/prototipo/IMG-20240408-WA0011.jpg" width="500"/>
  <p>Materiales utilizados.</p>
</div>

Este proyecto fue concebido con la premisa de desarrollarlo como un sistema modular, lo que implica que cualquier componente susceptible de modificarse o repararse pueda separarse del prototipo de manera sencilla sin comprometer su integridad. Para lograr este propósito, se empleó una amplia variedad de elementos de fijación, tales como tornillos, clavos, tuercas y cauchos, que facilitan el desmontaje y el reensamblaje de las partes involucradas en el sistema.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/IMG_20240407_140202626.jpg" width="500"/>
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/IMG-20240407-WA0033.jpg" width="500"/>
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/IMG-20240406-WA0021.jpg" width="500"/>
</div>

La parte de la construcción que resultó relativamente sencilla fue la creación de la cinta transportadora y el montaje del soporte para el rollo de etiquetas. Sin embargo, enfrentamos desafíos significativos al desarrollar el mecanismo para alimentar el papel en el rodillo motorizado y lograr traccionarlo de manera efectiva. El motor necesitaba ejercer una considerable fuerza, lo que a menudo resultaba en dificultades para su funcionamiento, llegando incluso a no encenderse en algunos casos. Para superar este obstáculo, ideamos un sistema de poleas que reducía la carga sobre el motor, permitiéndole operar de manera más eficiente.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/IMG-20240408-WA0017.jpg" width="500"/>
</div>


Además, inicialmente contemplábamos simplemente deslizar los papeles sobre una espátula para mantenerlos tensos. Sin embargo, nos dimos cuenta de que esto no garantizaba un movimiento uniforme del papel y podía provocar dobleces o desplazamientos que dejarían la etiqueta expuesta y sin adherir correctamente a la caja. Como solución, implementamos láminas de plástico para dirigir el papel de manera precisa y evitar cualquier irregularidad en su movimiento, asegurando así que las etiquetas quedaran correctamente posicionadas y listas para su aplicación en las cajas.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/IMG_20240407_130907800.jpg" width="500"/>
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/36d040088de770cc644b38278b2745d6d05f5eae/media/prototipo/20240407_134247.jpg" width="500"/>
</div>

Al final, nos enfrentamos a otro problema: la Arduino Uno no proporcionaba el amperaje suficiente para impulsar los motores según nuestras necesidades. Para resolver esta limitación, recurrimos al uso de un Driver Dual L298N, el cual nos permitió controlar dos motores DC paso a paso bipolar con una corriente de salida máxima de hasta 2.2 A. Esta solución la encontramos gracias al Video 5.

<div align="center">
  <img src="https://img.youtube.com/vi/0bxqxp9EkVI/hqdefault.jpg" width="350"/>
  <p>Video 5. Como usar el driver controlador de motores L298N. Tomado de <a href="https://www.youtube.com/watch?v=0bxqxp9EkVI">Neheyler Mecatrónico, 2021</a>.</p>
</div>

Sin embargo, la tarjeta que adquirimos presentaba fallos. Tras realizar múltiples pruebas con los motores y LEDs, concluimos que estaba defectuosa. Dado que no disponíamos de tiempo para obtener una nueva, decidimos que lo mejor sería dejar la maqueta funcionando mediante botones accionados manualmente para demostrar su funcionamiento en la presentación.

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/2d537d0b4a9b46a7f9f1ae04d84965136e765721/media/prototipo/IMG-20240407-WA0020.jpg" width="500"/>
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/2d537d0b4a9b46a7f9f1ae04d84965136e765721/media/prototipo/20240407_224027.jpg" width="500"/>
</div>