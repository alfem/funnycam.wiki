Con una webcam sencilla, un poco de código y bastante imaginación, se pueden hacer cosas divertidas como estas:

# Retratos con Disfraces

![Screenshot](https://raw.githubusercontent.com/alfem/funnycam/master/screenshot.jpg)

¿No has visto nunca un panel con unas figuras pintadas por donde asomas la cabeza para que te hagan una foto?

Pues eso mismo se puede hacer con una webcam.

Necesitarás:

* Un decorado o "panel virtual" en formato PNG con una zona transparente (por donde asomarás la cara).
*     Una webcam, a ser posible de 640x480 de resolución real (las cámaras más baratas dan esta resolución interpolada, y aunque también valen, se nota mucho)
*     Un ordenador con Linux o similar 

Receta:

Conecta la webcam y comprueba que existe el fichero /dev/video0, si no, mal vamos :-)
Instala el paquete python-opencv y python-pygame
Descarga el programa funnycam-costume.py y un panel de pruebas (o haz el tuyo). Recuerda que tiene que estár en formato PNG, y tener alguna zona transparente.
Ejecútalo con: 

>  python funnycam-costume.py

    Teclas:
*  + y - aumentan o disminuyen el brillo de la webcam
*  Pulsa 1 para ver el decorado sobre tu imagen
*  0 quita el decorado
*  ESPACIO para capturar una foto 

## Contactar

Si tienes sugerencias o mejoras, por aquí ando


