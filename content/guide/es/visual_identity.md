# Identidad visual

## Para qué sirve

Esta edición muestra los programas en la identidad visual de la institución: su logotipo en la parte superior de cada
programa, sus colores en las pestañas, los iconos, los botones y las selecciones, el nombre de la edición en la barra
de estado y en la página de inicio, y los logotipos de RockFace, de sus siete programas, de Mio y de la ventana de scripts en los colores de la edición.

## Antes de empezar

* La identidad viene con los instaladores de esta edición y es la única que muestran.

## Paso a paso

1. Abra cualquier programa: el encabezado con el logotipo y la franja está en la parte superior de la ventana.
2. **Ver → Tema oscuro** oscurece la ventana; el encabezado con el logotipo queda blanco, el fondo para el que se
   dibujó el logotipo.

## Opciones

| Dónde | Qué cambia |
|---|---|
| **Ver → Tema oscuro** | La paleta clara u oscura de la edición. |
| El instalador de la edición | La identidad de los programas. |

## Cómo funciona

El instalador de la edición trae el logotipo de la institución y los logotipos de la propia edición. La identidad
define la paleta de la interfaz (ventana blanca, los colores de la institución en las acciones, la pestaña activa y la
selección, con el texto siempre con un contraste de 4,5:1 o más) y coloca un encabezado sobre la cinta o las barras de
herramientas: el logotipo a la izquierda, el programa y el proyecto abierto a la derecha, y una franja fina en los
colores de la institución. Los iconos de las ventanas y de la barra de tareas, el logotipo de la página de inicio, los
botones que abren los programas y los accesos directos del instalador usan los logotipos de la edición.

## Desde un script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.logo("atlas", 256)              # el archivo del logotipo de Atlas en esta edición (PNG de 256 px)
```

## Límites y problemas comunes

* Las figuras y los informes exportados mantienen sus propios estilos; la identidad cambia solo las ventanas.

## Cobertura

O12 (la identidad visual de una edición).
