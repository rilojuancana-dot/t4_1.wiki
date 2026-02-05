Esta página responde al **Punto 6** de la tarea **T6_1**

# Miguel Souto

## Punto 1

El repositorio está creado con los criterios pedidos: wiki y `README.md`. Este último ofrece información redundante o innecesaria en el apartado de tecnologías usadas como *Dart*, *Material Design* o *Arquitectura MVVM*, ya que o son intrínsecos a usar **Flutter** o no son dignas de mención en este apartado. Por otra parte, la wiki tiene toda la información que se pidió, pero estructurada de manera confusa; con subapartados de otros temas en su página propia.

## Punto 2

Los comentarios en el código describen bien el funcionamiento de los distintos trozos del código. Sin embargo, algunos los encuentro innecesarios y que explican código perfectamente legible. Además, no se usó Dart Doc.

## Punto 3

Se han encontrado tooltips adecuados para botones que podrían confundir a algunos, como los que tienen un símbolo **+** y **-** para indicar que aumentan y disminuyen la cantidad de `Producto`. 

Además, se valida correctamente que el `Pedido` o el `id` no estén vacíos antes de guardarlos, aunque este último puede no ser un dígito y pasar desapercibido. 

Por último, se incluye un `Snackbar` para notificar de errores en la creación de un `Pedido` si no tiene productos.

## Punto 4

La wiki del repositorio ofrece la información solicitada, de manera completa y relacionada con el proyecto. Por otra parte, la organización en páginas no es la más intuitiva, ya que los subapartados de temas concretos se crearon en páginas separadas. Además, se echó en falta el uso de herramientas que ofrece **Markdown** para la presentación.

## Punto 5

La guía de despliegue explica dos plataformas distintas. Faltaron los despliegues para los diferentes sistemas operativos de escritorio e IOs. Sin embargo, el uso de Markdown se agradece y ambas explicaciones entran en detalle suficiente para que los usuarios puedan seguirlas sin necesidad de consultar otras fuentes.

# Alejandro García 

## Punto 1

El repositorio se creó con las características pedidas y el `README.md` tiene la información necesaria presentada de manera adecuada haciendo uso de las herramientas de **Markdown** para facilitar la lectura.

## Punto 2

Los comentarios en el código se han encontrado útiles y descriptivos de los que hace el código; leerlos fue suficiente para entender el proyecto. Quizás algunos métodos comentados contienen información sobreentendible, como los constructores de las clases de `Pedido` y `Producto`. Además se usó Dart Doc y se generó la API automáticamente. 

## Punto 3

Se han incluido tooltips en diferentes widgets a lo largo del proyecto de manera satisfactoria. Debo decir que algunos podrían no ser necesarios ya que todos los botones tienen uno. Por ejemplo, el tooltip de `FloatingActionButton` me parece correcto, pero el del `ElevatedButton` con texto: *"Cancelar"* en el menú de *Crear Pedido* se siente redundante.

Se han comprobado todos los posibles casos de información incompleta y nulos de manera satisfactoria, notificando mediante `Snackbars` en todos los casos.

## Punto 4

La wiki ofrece toda la información requerida, así como un índice personalizado en forma de `Sidebar`. Además, la explicación de la aplicación y las guías de despliegue se presentan usando **Markdown** de forma coherente para facilitar la lectura. Sin embargo, el tutorial de uso del proyecto contiene demasiada información superflua para mi gusto.

## Punto 5

La guía de despliegue cubre las plataformas más comunes, como *Vercel* y *Android*, y está presentada de manera amigable haciendo un correcto uso de **Markdown**. Sin embargo, creo que no llegan a servir como manuales por falta de información y detalle en cada uno de los pasos, por ejemplo, el paso de *Vercel* **"5.Click en "Deploy"** se me hace demasiado simple para lo que incluye.