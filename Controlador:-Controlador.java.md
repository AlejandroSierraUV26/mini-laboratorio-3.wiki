A partir de aquí se documentara el controlador.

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

![Controlador 9](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ed39e8a3-a73c-49f5-9aa8-5c5db46da286)




