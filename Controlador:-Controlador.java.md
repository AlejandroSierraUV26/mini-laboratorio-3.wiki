A partir de aquí se documentara el paquete Controlador en la cual se hizo la clase "Controlador.java"

![Controlador-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/6c111fa5-c647-4edd-9e96-4c6c4d662465)

Este fragmento de código pertenece a la clase Control en el paquete Controlador. A continuación, se presenta una descripción de cada componente del código:

![Controlador-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/7d105dea-dda8-454a-aad2-278567d1ff0a)

Se importan las clases y paquetes necesarios para el código, incluyendo ActionEvent, ActionListener, JOptionPane, Dulce y Ventana.

![Controlador-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/25ae1a99-37e9-4183-80ed-55209b5be4b4)

Se define la clase Control que implementa la interfaz ActionListener. La clase tiene dos variables de instancia: modelo de tipo Dulce y vista de tipo Ventana. Estas variables se utilizan para acceder al modelo de datos y a la vista.

![Controlador-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/adaf0d27-7a6e-46e2-a2b6-17c1750e03cd)

El método iniciarVista() se encarga de inicializar la vista (Ventana) y configurar sus propiedades. Establece el tamaño de la ventana, el título, la ubicación y la capacidad de redimensionamiento. Luego, se asigna el controlador a los botones de la vista, utilizando un bucle for para agregar un ActionListener a cada botón del panel principal y otros botones específicos. Por último, hace visible la vista.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador-5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/bb601314-2cfc-48a1-8896-d04133e4c10f)

Dentro del método actionPerformed() de la clase Control, se proporciona una implementación para manejar eventos de acción. Aquí se presenta una parte del código:

![Controlador-5-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/2cd2ba9b-c0d9-4e0a-8fbc-cd82575b7e03)

Se obtiene el elemento seleccionado de la lista desplegable categorias en la vista y se guarda en la variable categoriaSeleccionada de la vista.

![Controlador-5-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/f1333866-0556-41ec-8deb-3ba71edd86d5)

Se verifica si el evento de acción se generó por el primer botón del panel principal en la vista.

En este caso, si el evento de acción se generó por el primer botón del panel principal, se realiza la lógica para mostrar el panel de inserción en la vista. Se oculta el panel principal, se muestra el panel de inserción y se agrega al contenedor de la vista.

![Controlador-6](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/4789ad34-1852-49f5-9c53-f66c21686382)

se maneja el evento de acción generado por el botón vista.botonEnviarInsertar. Aquí se presenta una descripción del código:

![Controlador-6-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/8a07b392-a1e4-4312-a124-776cd029e845)

Se verifica si el evento de acción fue generado por el botón vista.botonEnviarInsertar.

![Controlador-6-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/5a40e9e3-17bf-4da3-b63b-52743f5b70fe)

Se inicializan las variables cantidad y precio con un valor predeterminado de 0. También se declara la variable ValorError como false.

![Controlador-6-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/95fde404-44c4-4b3f-9294-6a888ff4b1ab)

Se verifica si algún campo de texto en la vista está vacío. Si es así, se muestra un mensaje de advertencia utilizando JOptionPane.showMessageDialog() indicando al usuario que llene todas las casillas.

![Controlador-6-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/1085e3e3-31d3-4e36-a5bb-8728ac53a6cc)

Si todos los campos de texto están llenos, se realiza un intento de convertir los valores ingresados en los campos de texto areaTextoPrecio y areaTextoCantidad a tipo short. Si la conversión es exitosa, se asignan los valores a las variables precio y cantidad. Si ocurre una excepción NumberFormatException, se establece ValorError como true.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 7](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/63068d74-b729-4f48-b4ab-a56aa34cca99)

Este fragmento de código hace parte del else if anterior. Entonces a continuación se presenta una descripción de cada componente del código:

![Controlador 7-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/7f82c943-7585-4f78-b7d0-e628c99c7fb8)

Se realiza la lógica para generar un código aleatorio utilizando letras y números. Se generan tres letras aleatorias y luego se generan tres números aleatorios.

![Controlador 7-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/4fc47951-dcda-441d-a2dc-21f3fde91794)

Se verifica si ValorError es true, lo que significa que ocurrió un error en la conversión de valores. En tal caso, se muestra un mensaje de advertencia.

![Controlador 7-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/aae4e192-e5c8-4785-be61-59cd02e00db0)

Si no hay errores, se crea un nuevo objeto Dulce utilizando los valores ingresados y el código generado. Luego, se agrega el objeto a la lista de dulces del modelo.

![Controlador 7-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/11eb1636-69bc-4360-8e01-92987c3e7b21)

Se muestra un mensaje informativo que muestra el código generado.

![Controlador 7-5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/665c73df-ffb4-4c06-b5fc-ff16de3d1ebf)

Se restablecen los campos de texto a su estado inicial y se oculta el panel de inserción. Luego, se muestra el panel principal y se agrega a la vista.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 8](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/087a5fd8-6c4b-43ef-9947-845cea2468b6)

se manejan dos eventos de acción adicionales. Aquí está la descripción de esos eventos:

![Controlador 8-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/01400439-0441-4d42-b20a-939d4ca08aef)

Si el evento proviene del botón vista.botonesPanelPrincipal[1], se verifica si la lista de dulces del modelo contiene al menos un elemento. Si es así, se oculta el panel principal y se muestra el panel de actualización. En caso contrario, se muestra un mensaje de advertencia indicando que no se pueden actualizar dulces si no se ha ingresado al menos uno.

![Controlador 8-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/5a33f7f7-a706-4590-a489-fb3c3742770f)

Si el evento proviene del botón vista.botonEnviarActualizar, se itera sobre la lista de dulces del modelo para buscar si existe un dulce con el código ingresado en el campo de texto vista.areaTextoActualizar. Si se encuentra una coincidencia, se verifica si el campo de texto está vacío o si su longitud es menor que 6 caracteres. Si alguna de estas condiciones se cumple, se muestra un mensaje de advertencia indicando que el código debe tener 6 caracteres. En caso contrario, se establece el código como etiqueta en el panel de actualización de datos y se muestra ese panel.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 9](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/2a3f4700-99f0-4222-b2eb-26079d94f05f)

se maneja otro evento de acción. Aquí está la descripción de ese evento:

![Controlador 9-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/df0fe9a0-7732-4c3f-afb3-c11acbe9de65)

Si el evento proviene del botón vista.botonEnviarActualizarOpciones, se realizan las siguientes acciones:

Se inicializan variables booleanas para verificar si hay campos vacíos y si hay errores en los valores ingresados.

Se declaran las variables cantidad_actualizar y precio_actualizar como de tipo Short e inicializadas con el valor 0.

![Controlador 9-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/0f9a4ec8-afd7-4b03-bd35-257e57a02d36)

Se obtienen los valores ingresados en los campos de texto y se eliminan los espacios en blanco al principio y al final.

![Controlador 9-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/efec9fe8-7726-45af-9794-7268d84069ed)

Se verifica si todos los campos están vacíos. Si es así, se muestra un mensaje de advertencia indicando que se debe seleccionar y llenar al menos una opción para actualizar.

![Controlador 9-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/0d5f7c2c-5624-48ef-8629-dcf232b0a167)

Se intenta convertir los valores de precio y cantidad ingresados en los campos de texto a tipos short, pero solo si ambos campos no están vacíos. Si ocurre algún error en la conversión, se muestra un mensaje de advertencia indicando que solo se permiten valores numéricos en los campos de precio y cantidad.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 10](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/a5b62562-8fa6-40b2-b623-194020b1259d)

se realiza la actualización de los datos de un producto en la lista de dulces.

![Controlador 10-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/07842ad0-36a9-4e02-a1f4-dad0aa8fea80)

Se verifica si campos_vacios es true y !ValorError es true, lo que significa que no hay campos vacíos y no hubo errores en los valores ingresados.

![Controlador 10-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/e3b72fd2-f7bd-4a77-833e-bca6293fd23d)

Se recorre la lista de dulces (modelo.lista_dulces) para encontrar el producto que coincide con el código ingresado en el campo de texto (vista.areaTextoActualizar).

![Controlador 10-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/6c4183f6-d715-4d65-be68-4f712f7a0d22)

Dentro del bucle, se verifica qué opciones de actualización se han seleccionado mediante los checkboxes (vista.checkBox1, vista.checkBox2, vista.checkBox3). Si una opción está seleccionada, se actualiza el campo correspondiente del producto.

![Controlador 10-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/50f3ecba-b138-43a7-8169-035d1d24c982)

Después de realizar la actualización, se muestra un mensaje de información indicando que el producto ha sido actualizado, se reinician los checkboxes y los campos de texto relacionados, se oculta el panel de actualización de datos y se muestra el panel principal en la vista.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 11](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/287de02c-c485-4b1c-9ab7-3a70cd27e537)

se maneja el evento cuando se presiona el botón correspondiente al índice 2 en el arreglo vista.botonesPanelPrincipal. Este botón se utiliza para mostrar el panel de eliminación en la vista.

Se verifica si la lista de dulces (modelo.lista_dulces) tiene al menos un elemento, también se muestra el panel de eliminación.

Si la lista de dulces tiene elementos, se oculta el panel principal y se muestra el panel de eliminación en la vista. En caso contrario, se muestra un mensaje de advertencia indicando que no se pueden eliminar dulces si no se ha ingresado al menos uno.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 12](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/36a693af-7cb9-493c-95f7-8fa90ad832d3)

se maneja el evento cuando se presiona el botón vista.botonEliminar. Este botón se utiliza para eliminar un producto de la lista de dulces.

![Controlador 12-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/f3a4e5a0-ab7b-4952-88d2-f15a34f6adbd)

Se obtiene el contenido del campo de texto de eliminación y se realiza un recorrido en la lista de dulces para buscar un producto con el código ingresado.

![Controlador 12-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/7e4623e3-5267-4db6-aac6-440a57fcaffe)

Si se encuentra un producto con el código ingresado, se verifica que el código tenga una longitud de 6 caracteres y se procede a eliminar el producto de la lista de dulces.

![Controlador 12-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/0b6dcd33-8966-4424-ae87-557e53348d79)

Si no se encuentra un producto con el código ingresado, se muestra un mensaje de advertencia indicando que el código parece no existir.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 13](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/03e0cbb4-c674-4fad-b038-7fac5a7ec1ec)

A continuación se documenta cada fragmento del código:

![Controlador 13-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/f0567313-2aa2-42e2-8c95-999878589c3e)

Este bloque de código se ejecuta cuando se activa un evento en el cuarto botón del arreglo llamado botonesPanelPrincipal dentro de un objeto vista. La acción realizada consiste en ocultar el panel principal y mostrar el panel de búsqueda en la interfaz gráfica.

![Controlador 13-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/67cccadc-af60-47fe-a011-4b9a2bc35aeb)

Este bloque de código se ejecuta cuando se activa un evento en el llamado botonBuscar dentro de un objeto vista. 

El propósito de este bloque es realizar una búsqueda en una lista de dulces (presumiblemente almacenada en un objeto modelo) utilizando un código ingresado por el usuario.

Se obtiene el texto ingresado en el componente de área de texto llamado areaTextoBuscar y se almacena en la variable llamada contenido9 después de eliminar cualquier espacio en blanco alrededor.

Luego se itera sobre la lista de dulces (modelo.lista_dulces) para encontrar el dulce con el código ingresado.

Si se encuentra un dulce con el código ingresado, se verifica si el código tiene una longitud menor a 6 caracteres o si está vacío. En caso afirmativo, se muestra un mensaje de advertencia.

Si el código tiene una longitud válida, se actualizan las etiquetas de búsqueda en la interfaz gráfica con los datos del dulce encontrado.

Si no se encuentra un dulce con el código ingresado, se muestra un mensaje de advertencia.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![Controlador 14](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/263a2dc1-6114-4a66-9780-f3b86f4e0c3e)

Aquí está la documentación para las partes adicionales del código:

![Controlador 14-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/52f1924d-6d7e-4438-9423-d6edb5ce92d1)

Este bloque de código se ejecuta cuando se activa un evento en el botón llamado botonRegresar dentro de un objeto vista. La acción realizada consiste en restablecer los campos de búsqueda en la interfaz gráfica (areaTextoBuscar, etiquetaBuscarNombre, etiquetaBuscarCategoria, etiquetaBuscarCantidad, etiquetaBuscarPrecio), ocultar el panel de búsqueda y mostrar el panel principal.

![Controlador 14-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/48e4be82-0e61-40e4-9709-3041a507f263)

Este bloque de código se ejecuta cuando se activa un evento en el quinto botón del arreglo llamado botonesPanelPrincipal dentro de un objeto vista. La acción realizada consiste en iterar sobre la lista de dulces (modelo.lista_dulces) y mostrar los datos de cada dulce en un componente de área de texto llamado areaTextoListar en la interfaz gráfica. Luego, se oculta el panel principal y se muestra el panel de listar.

![Controlador 14-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/dc57fc15-019b-454f-b239-02ebedc0934a)

Este bloque de código se ejecuta cuando se activa un evento en el botón llamado botonRegresarListar dentro de un objeto vista. La acción realizada consiste en restablecer el contenido del componente de área de texto areaTextoListar, ocultar el panel de listar y mostrar el panel principal.

FIN DE LA DOCUMENTACIÓN


