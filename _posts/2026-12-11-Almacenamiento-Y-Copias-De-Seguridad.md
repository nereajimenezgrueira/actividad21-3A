---
title: "Almacenamiento y copias de seguridad"
date: 2019-04-18T15:34:30-04:00
categories:
  - blog
tags:
  - Jekyll
  - update
---
# Almacenamiento y copias de seguridad: RAID
Todos los ordenadores, así como smartphone, entre otros equipos informáticos, disponen de unidad de almacenamiento. Hoy en día tenemos rendimientos excepcionales gracias a los SSD, pero hace años no era así. Debido a la lentitud de los HDD y otras necesidades, se desarrollaron las configuraciones RAID de discos duros.  
RAID es un acrónimo del inglés que significa Redundant Array of Independent Disks, literalmente «matriz de discos independientes redundantes». Debes saber que no todas estas configuraciones ofrecen redundancia, es depende del caso. Además, existen diferentes tipos o maneras en las que se ofrece redundancia.

La idea primaría de las configuraciones RAID es proteger la información almacenada en la unidad de almacenamiento ante fallos. Aunque hay diferentes configuraciones que obvian esta parte y solo buscan mejorar las velocidades de transferencia. Incluso, existen configuraciones avanzadas que ofrecen ambas características.

Fundamentalmente, lo que se hace es generar un único volumen de unidades de almacenamiento que funcionan en conjunto. Básicamente, tenemos dos tipos de configuraciones, como son las siguientes:

* Disk mirroring: Es un tipo de configuración RAID que busca redundancia de datos ante un posible fallo en una de las unidades de almacenamiento
* Disk stripping: Esta configuración RAID que no busca redundancia, sino conseguir mayores velocidades de transferencia de datos  

![Discos duros]({{ '/assets/images/discoDuro.jpeg' | relative_url }})


Un sistema RAID funciona emplazando los datos en varios discos duros, y permitiendo que las operaciones de entrada y salida (I/O) funcionen de manera balanceada, mejorando el rendimiento. En otras palabras, o bien los datos se escriben en ambos discos al mismo tiempo, o bien se escribe un dato en uno, y otro dato en otro para repartir el trabajo. Los sistemas RAID se presentan en el sistema operativo como si fueran un único disco lógico, dado que consisten en un solo volumen.

Dicho de otra manera, lo que hacen es almacenar una información dividida entre varias unidades distintas. De esta manera se accede a ellos en paralelo y se duplica la velocidad de acceso. Sin embargo, en el caso de los discos duros esta función no se suele encontrar en los PC domésticos.

Para que un sistema RAID funcione es necesaria la presencia de una controladora RAID, y puede ser o bien por hardware, o bien por software. A día de hoy, la gran mayoría de PC de usuario ya cuentan con una controladora RAID por software integrada en la BIOS de la placa base, y de hecho las controladoras por hardware tan solo se usan en entornos empresariales a día de hoy.  

![Tabla Raid]({{ '/assets/images/raid.jpeg' | relative_url }})