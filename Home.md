# P.A.C.O.
_Personalidad Artificial Controlada por Objetivos_

## Instalación de ROS 2 jazzy
Revisa nuestra [[InstalarROS2|Guía de Instalación]]. 

## Dispositivos de cómputo

El código de P.A.C.O. se distribuye actualmente entre los siguientes componentes de hardware:

* [Laptop con tarjeta NVidia](https://www.lenovo.com/mx/es/p/laptops/ideapad/ideapad-serie-y/ideapad-y700-(15)/88ipy700618?orgRef=https%253A%252F%252Fwww.qwant.com%252F) y Ubuntu 24.04 _(por actualizar a Ubuntu 26.04)_. Como cerebro del robot.
* [RaspberryPi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) con Debian Bookworm _(por actualizar a Trixi)_. Como puente entre ROS2 y el Arduino Mega.
* [Arduino Mega 2560](https://docs.arduino.cc/hardware/mega-2560/).  Para el control de llantas y recepción de información de codificadores.
* [Robotis CM-700](https://emanual.robotis.com/docs/en/parts/controller/cm-700/).  Para el control del cuello.
* Tarjeta [Geekduino](https://web.archive.org/web/20191119080415/https://www.robotgeek.com/robotgeek-geekduino), compatible con Arduino Duemilanove.  Para controlar el [brazo](https://web.archive.org/web/20170313064618/https://www.robotgeek.com/robotgeek-snapper-robotic-arm).