# Tabla de contenido
1. [Resumen](#resumen)
1. [Introducción](#introduccion)
1. [Diseño del proceso](https://github.com/lsofia20/auto-segundo-examen/wiki/Dise%C3%B1o-del-proceso)
1. [Implementación en CODESYS](https://github.com/lsofia20/auto-segundo-examen/wiki/Implementaci%C3%B3n-en-CODESYS)
1. [Implementación en OpenPLC](https://github.com/lsofia20/auto-segundo-examen/wiki/Implementaci%C3%B3n-en-OpenPLC)
1. [Fabricación del prototipo funcional](https://github.com/lsofia20/auto-segundo-examen/wiki/Fabricaci%C3%B3n-del-prototipo-funcional)

# Resumen
En esta wiki se abordará la información correspondiente al proceso que se automatizará y controlará, que es una linea de etiquetado para cajas, así como las etapas de diseño, desarrollo, implementación y simulación utilizando **CODESYS**. Posteriormente, se llevará a cabo la validación del funcionamiento del proceso mediante el uso de **OpenPLC** y un microcontrolador Arduino Uno, que actuará como el PLC del circuito.

Este taller fue elaborado por Alejandro Buelvas García y Laura Sofía Núñez Rincón para el curso de Automatización y Control de Procesos de la Universidad de La Sabana.

# Introducción
El propósito de este proyecto es automatizar los procedimientos en la empresa Lácteos Chía S.A., dedicada a la elaboración de productos lácteos. Con el fin de mejorar la eficiencia y la competitividad en el mercado, se busca automatizar el proceso de etiquetado y codificación de las cajas. Actualmente, este proceso se lleva a cabo de manera manual, en el cual un operario recibe las cajas y las coloca en una cinta transportadora, tal como se puede ver en la Figura 1. Luego, otro operario retira una etiqueta del rollo correspondiente y la adhiere en la parte superior de la caja, tal como se ve en la Figura 2. Acto seguido, activa manualmente la cinta al concluir cada ciclo de etiquetado y codificación para proceder con su envío a producción. 

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/cb56b5ee9792f6e80c629ea942e9c513bd376266/media/introduccion/1.png" width="400"/>
  <p>Figura 1. Banda transportadora del proceso de empaquetamiento de productos. Tomada de <a href="https://acaciatec.com/como-mejorar-etiquetado-productos-almacen">https://acaciatec.com/como-mejorar-etiquetado-productos-almacen"</a>.</p>
</div>

<div align="center">
  <img src="https://github.com/lsofia20/auto-segundo-examen/blob/cb56b5ee9792f6e80c629ea942e9c513bd376266/media/introduccion/2.png" width="400"/>
  <p>Figura 2. Etiquetamiento y codificación de las cajas. Tomada de <a href="https://www.noegasystems.com/blog/logistica/etiquetado-y-codificacion-de-las-mercancias-en-el-almacen">https://www.noegasystems.com/blog/logistica/etiquetado-y-codificacion-de-las-mercancias-en-el-almacen</a>.</p>
</div>


Teniendo en cuenta lo anterior, el enfoque del proyecto se centra en automatizar el proceso desde que la caja llega a la cinta transportadora hasta que sale con una etiqueta pegada en su parte superior. Se utilizará un prototipo rápido funcional que incluirá un microcontrolador Arduino Uno que actuara como un PLC, LEDs, servomotores, y una protoboard.