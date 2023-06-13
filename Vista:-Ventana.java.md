A partir de aquí se documentara el paquete Vista en la cual se hizo la clase "Ventana.java"

![Paquete 1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ff9ccec7-3925-47f7-8746-de05e4419deb)

El código en esta imagen importa varias clases del paquete javax.swin y java.awt para construir la interfaz gráfica.

![Paquete 2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/c1c8df56-4a3f-486b-934d-78b1fbd704fd)

-La clase Ventana extiende JFrame, lo que significa que es una ventana de la interfaz gráfica de usuario.

-Declara una variable imagenIcono del tipo ImageIcon, que se utilizará para almacenar una imagen que se mostrará como icono de la ventana.

![Paquete 2-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/1aa77b02-8282-4b6f-8b6f-855fa39032ad)

Estas declaraciones definen varios paneles que se utilizarán para organizar y mostrar componentes en la ventana.

![Paquete 2-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/981ba3e7-9dd8-4f0c-9025-9acf212aeb83)

Estas declaraciones definen varias etiquetas (JLabel) que se utilizarán para mostrar texto o imágenes en la ventana.

![Paquete 2-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/4bd44bcd-76fe-488f-8ae9-4a5d4a10aec5)

-Declara un arreglo de botones (JButton) llamado botonesPanelPrincipal que contendrá 5 botones.

-Declara un arreglo de etiquetas (JLabel) llamado etiquetasPanelInsertar que contendrá 4 etiquetas.

![Paquete 2-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/91d780a6-274e-4d6e-acb5-c13662301218)

Declara arreglos de cadenas (String) que almacenan las opciones para los paneles principales y las etiquetas.

![Paquete 2-5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/38c6659f-857e-45b1-bb12-0de37dea3a84)

-Declara varios botones (JButton) que se utilizarán en la ventana.

-Declara varias áreas de texto (JTextArea) que se utilizarán para ingresar o mostrar texto en la ventana.

-Declara un arreglo de cadenas (String) que contiene opciones para el combo box (JComboBox) y luego se crea el combo box categorias utilizando ese arreglo.

-Declara varias cadenas (String) que se utilizarán para almacenar contenido o información ingresada en la ventana.

-Declara varios paneles de desplazamiento (JScrollPane) que se utilizarán para agregar barras de desplazamiento a componentes que lo requieran.

-Declara varios checkboxes (JCheckBox) que se utilizarán para seleccionar opciones en la ventana.

-Y por último se hace el constructor de la clase Ventana. Llama al método iniciarComponentes() para configurar los componentes de la ventana y luego establece la operación de cierre de la ventana cuando se hace clic en el botón de cierre.

-------------------------------------------------------------------------------------------------------------------------------------------------------

A partir de aqui se documentará  "private void iniciarComponentes()"

![Paquete 3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/919c0c8f-1252-49db-ac6e-fa09733dedb9)

El método iniciarComponentes() se encarga de inicializar y configurar los componentes de la ventana.

![Paquete 3-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/5788a597-602f-4103-8d0a-7761148b1f55)

Crea un nuevo panel llamado panelPrincipal y lo agrega al contenido del contenedor principal de la ventana.

![Paquete 3-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/b128b426-2533-4289-a4c9-bb890f7ed10f)

Crea un objeto ImageIcon llamado imagenIcono, que carga la imagen "Rincon_Dulce.jpg" ubicada en el directorio "/imagen" del proyecto. Luego, crea un JLabel llamado logoRinconDulce utilizando imagenIcono y lo agrega al panelPrincipal. El panelPrincipal utiliza un diseño de cuadrícula de 2 filas y 1 columna para organizar sus componentes y también establece el color de fondo del panelPrincipal como "#FFF3F9", que es un color codificado en hexadecimal.

![Paquete 3-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/c2227c92-e8bf-46a6-b28f-d494720ff9c8)

Crea dos paneles adicionales: panelPrincipal2 y panelPrincipal3. panelPrincipal2 utiliza un diseño de borde y panelPrincipal3 utiliza un diseño de cuadrícula de 5 filas y 1 columna.

![Paquete 3-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/284909e6-344d-44ca-b08d-71b7a1013554)

Dentro de un bucle for, se crean y configuran los botones del panelPrincipal3. Cada botón se inicializa, se establece su fuente, texto y borde, y se agrega al panelPrincipal3.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/34bb9a71-b144-4925-882a-65c1c69c8675)

continuamos con la inicialización y configuración de los paneles de la ventana.

![Paquete 4-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/23b82f93-27de-4e73-b865-5bd102a612a8)

-Se crean tres paneles adicionales: panelEspacioDerecha, panelEspacioIzquierda y panelEspacioAbajo.

-Se establecen las dimensiones preferidas de los paneles panelEspacioDerecha y panelEspacioIzquierda con una anchura de 160 píxeles y la altura se mantiene automática (0). La dimensión preferida del panelEspacioAbajo se establece con una altura de 20 píxeles y la anchura se mantiene automática (0).

![Paquete 4-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/9c346ca9-3a94-443a-abc7-2c820f691fc7)

Se establece el color de fondo de los paneles panelEspacioDerecha, panelEspacioIzquierda y panelEspacioAbajo como "#FFF3F9", que es un color codificado en hexadecimal.

![Paquete 4-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ec3a5b7d-0e45-4540-8670-b33b7ce38017)

-Se agregan los paneles panelEspacioDerecha, panelEspacioIzquierda y panelEspacioAbajo al panelPrincipal2 utilizando la ubicación específica dentro del diseño de borde (BorderLayout). El panelEspacioDerecha se agrega al este (EAST), el panelEspacioIzquierda al oeste (WEST) y el panelEspacioAbajo al sur (SOUTH).

-Se agrega el panelPrincipal3 al panelPrincipal2 en el centro (CENTER) del diseño de borde. Luego, el panelPrincipal2 se agrega al panelPrincipal.

![Paquete 4-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/563bdc45-5a91-4b4a-9893-145880209b6d)

Se crean dos paneles adicionales: panelInsertar y panelInsertarEtiquetas. panelInsertar utiliza un diseño de borde y panelInsertarEtiquetas utiliza un diseño de cuadrícula de 4 filas y 2 columnas. Además, se establece el color de fondo del panelInsertarEtiquetas como "#FFF3F9".

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/2067fdd6-e364-4d6e-887a-8de9d3bafe5c)

En este fragmento de código se crearon y configuraron los componentes de texto y el JComboBox en la ventana.

![Paquete 5-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/9624efd5-cc1b-4619-ae4c-1d92852ee1c3)

-Se crean tres objetos de tipo JTextArea llamados areaTextoNombre, areaTextoPrecio y areaTextoCantidad.

-Se establece la fuente del texto en los objetos areaTextoNombre, areaTextoPrecio y areaTextoCantidad como "Arial" con negrita y tamaño de fuente 25.

![Paquete 5-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/967eb324-9ed6-4617-8505-1b20bde8ebec)

-Se crean tres objetos de tipo JScrollPane llamados scroll, scroll2 y scroll3, que se utilizan para agregar barras de desplazamiento a los objetos areaTextoNombre, areaTextoPrecio y areaTextoCantidad. Las barras de desplazamiento vertical están desactivadas (VERTICAL_SCROLLBAR_NEVER), mientras que las barras de desplazamiento horizontal están siempre activas (HORIZONTAL_SCROLLBAR_ALWAYS).

-Se establece un borde personalizado con un ancho de 30 píxeles para los objetos scroll, scroll2 y scroll3. El color del borde se establece como el color de fondo del panel principal, codificado en hexadecimal (#FFF3F9).

![Paquete 5-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/de1a5ef8-7455-4633-bbe8-c6f66cce8437)

Se crea un objeto JComboBox llamado categorias utilizando el arreglo opciones como elementos disponibles en la lista desplegable. Se establece un borde personalizado y una fuente para el JComboBox.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 6](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/4a52ba9c-764e-4124-8c56-c099a41a984b)

El bucle for itera sobre el arreglo etiquetasPanelInsertar y realiza las siguientes acciones para cada iteración:

-Se crea un objeto JLabel llamado etiquetasPanelInsertar[i].

-Se establece el texto del JLabel utilizando el arreglo opcionesPanelEtiquetas en la posición i.

-Se establece la fuente del texto en negrita y tamaño de fuente 40.

-Se alinea el texto en el centro horizontal (SwingConstants.CENTER).

-Dependiendo del valor de i, se agrega el JLabel correspondiente y un componente de desplazamiento al panelInsertarEtiquetas. Si i es igual a 0, se agrega el primer JLabel y el componente de desplazamiento scroll, si i es igual a 1, se agrega el segundo JLabel y el JComboBox categorias, si i es igual a 2, se agrega el tercer JLabel y el componente de desplazamiento scroll2, y si i no cumple ninguna de las condiciones anteriores, se agrega el cuarto JLabel y el componente de desplazamiento scroll3.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 7](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/e4086ecb-dd66-4d27-a110-e67c23c48720)

Se siguen creando y configurando componentes adicionales en la ventana.

![Paquete 7-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/8ac321e4-9eb9-492d-9f57-c3d1ade13d46)

Se crea un objeto JButton llamado botonEnviarInsertar con el texto "Enviar".

![Paquete 7-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/f5e1c7eb-dba4-4e6a-bf7d-b48d77c07a35)

Se agrega el panel panelInsertarEtiquetas al panel panelInsertar utilizando el esquema de diseño de BorderLayout, con ubicación en el centro. Luego, se agrega el botón botonEnviarInsertar al panel panelInsertar en la ubicación sur del BorderLayout.

![Paquete 7-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ed13e3e2-e450-4e54-a9ba-b891fdf25f31)

-Se crean tres paneles panelActualizar, panelActualizarDatos y panelActualizarOpciones, con diferentes esquemas de diseño de cuadrícula.

-Se establece el color de fondo de los paneles panelActualizar, panelActualizarDatos y panelActualizarOpciones como el color especificado en hexadecimal (#FFF3F9).

![Paquete 7-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ca157081-fc03-4937-9d65-cf26bf1a6d52)

Se crea un objeto JLabel llamado etiquetaActualizar con el texto "Ingrese el código". Se establece la fuente del texto en negrita y tamaño de fuente 40, y se alinea el texto en el centro horizontal.

![Paquete 7-5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/1e8ef594-bd9c-4e1d-a709-b14f7d6d7d3f)

Se crea un objeto JTextArea llamado areaTextoActualizar. Se establece un borde personalizado con un ancho de 45 píxeles para el área de texto. Se establece la fuente del texto en negrita y tamaño de fuente 50. Se agrega un KeyListener al área de texto para limitar la longitud del texto a 6 caracteres, consumiendo los eventos de teclado adicionales.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 8](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/3e765fc9-d614-4cc0-b4d3-c900a980847b)

Se continúa configurando los componentes de la ventana

![Paquete 8-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/48e2ccfd-ce96-46ec-818e-cf67b26f3862)

-Se crea un objeto JButton llamado botonEnviarActualizar con el texto "Enviar". Se establece un borde personalizado con un ancho de 50 píxeles y se configura la fuente del texto en negrita y tamaño de fuente 30.

-Se agregan la etiqueta etiquetaActualizar, el área de texto areaTextoActualizar y el botón botonEnviarActualizar al panel panelActualizar.

![Paquete 8-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/29ef687d-1c54-4a66-a71c-3150b91523a8)

Se crea un objeto JLabel llamado etiquetaActualizarDatos con el texto "CODIGO". Se establece la fuente del texto en negrita y tamaño de fuente 40, y se alinea el texto en el centro horizontal.

![Paquete 8-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/1833479c-2936-4b07-a777-5d2baad08579)

Se crean tres objetos JCheckBox llamados checkBox1, checkBox2 y checkBox3 con los textos "Nombre", "Precio" y "Cantidad" respectivamente. Se establece el color de fondo de los checkboxes como el color especificado en hexadecimal (#FFF3F9). Además, se configura la fuente del texto en negrita y tamaño de fuente 20.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 9](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/026afd9e-09e3-4fcf-a08a-3fc63108612b)

En este fragmento de código se agregan escuchadores de eventos a los checkboxes checkBox1, checkBox2 y checkBox3. Cada escuchador de eventos implementa la interfaz ItemListener y define el método itemStateChanged(ItemEvent e) para responder a los cambios de estado de los checkboxes.

Se agrega un escuchador de eventos al checkBox1. Cuando el estado del checkbox cambia, se verifica si ha sido seleccionado (ItemEvent.SELECTED). Si es así, se hace visible el scroll4 que contiene un área de texto. Si no ha sido seleccionado, se oculta el scroll4.

De manera similar, se agregan escuchadores de eventos a checkBox2 y checkBox3 para controlar la visibilidad de scroll5 y scroll6 respectivamente, según el estado de los checkboxes.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 10](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/2bb8579c-7c03-4176-a75e-5751279363a1)

Continuamos con la configuración de los componentes de la ventana

![Paquete 10-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/795a87bb-33b0-442b-ac91-b927cb7f3eeb)

Se crean dos etiquetas de relleno (etiquetaRelleno1 y etiquetaRelleno2) que se utilizan para crear espacios en blanco en el diseño del panel.

![Paquete 10-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/dff86b60-ee0d-4088-87bb-04d2c997d334)

Se crean tres áreas de texto (areaTextoActualizarNombre, areaTextoActualizarPrecio y areaTextoActualizarCantidad) para ingresar los nuevos valores de actualización.

![Paquete 10-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/b5a751f9-95a1-4f99-b061-eb44e4ab2467)

Se crean tres objetos JScrollPane (scroll4, scroll5 y scroll6) que contienen las áreas de texto de actualización. Estos componentes permiten desplazarse dentro de las áreas de texto cuando el contenido excede el tamaño visible.

![Paquete 10-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/86e29b61-989a-473f-b650-25238de30c61)

-Se crea un botón de envío (botonEnviarActualizarOpciones) para enviar las opciones de actualización. Se le asigna un texto y se le aplica un estilo de fuente y un borde personalizado.

-Inicialmente, los scrolls de las áreas de texto de actualización se establecen como invisibles para ocultarlos. Su visibilidad se controlará mediante los checkboxes correspondientes en la interfaz.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 11](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/6f42c407-49c7-4002-91b5-885cfee83c67)

Se inicia la configuración del panel de eliminación

![Paquete 11-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/8a8e8764-6b74-43f2-a085-4f6acb9ed8d8)

Se agregan los componentes al panel panelActualizarOpciones. Los checkboxes y scrolls corresponden a las opciones de actualización, y las etiquetas de relleno se utilizan para espaciar visualmente los componentes. El botón botonEnviarActualizarOpciones se agrega al final.

![Paquete 11-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/0c504525-4394-4664-8a06-2ef4fc28e89d)

Se agregan los componentes al panel panelActualizarDatos. La etiqueta etiquetaActualizarDatos se muestra en la parte superior y el panel panelActualizarOpciones, que contiene las opciones de actualización, se muestra debajo.

![Paquete 11-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/70e924e8-09e6-4688-a792-a624b7a3a88d)

Se configura el panel de eliminación panelEliminar con un diseño de borde y un fondo de color. Se crea la etiqueta etiquetaEliminar para indicar al usuario que ingrese el código a eliminar. La etiqueta tiene un tamaño de fuente grande y se alinea al centro.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 12](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/e12c30b6-48d2-4e55-9d04-f6e5ba5a5e1b)

Se continúa la configuración del panel de eliminación y se comienza a configurar el panel de búsqueda.

![Paquete 12-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/e0471fce-bf42-4556-ace8-a05d12108074)

Se configura el panel de eliminación panelEliminar con la etiqueta etiquetaEliminar en la parte superior, el área de texto areaTextoEliminar en el centro y el botón botonEliminar en la parte inferior.

![Paquete 12-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/998ec68a-1fe0-45f0-85fb-3bed7aafe97a)

Se crea el panel de búsqueda panelBuscar con un diseño de cuadrícula de 2 filas y 1 columna. Además, se crea el panel panelBuscarSuperior con un diseño de cuadrícula de 3 filas y 1 columna, y se establece su color de fondo.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 13](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/5d992314-4d19-4f1c-bbbd-0f187752f82e)


Se configuran los elementos restantes del panel de búsqueda.

-Se crea la etiqueta etiquetaBuscar con el texto "Ingrese el código" y se configura su estilo y alineación. Luego, se crea el área de texto areaTextoBuscar con un borde y estilo de fuente personalizados, y se agrega un KeyListener para limitar su longitud. Finalmente, se crea el botón botonBuscar con un borde y estilo de fuente personalizados.

-El panel panelBuscarSuperior se actualiza agregando los elementos etiquetaBuscar, areaTextoBuscar y botonBuscar.

-También se crean las etiquetas etiquetaBuscarNombre, etiquetaBuscarCategoria, etiquetaBuscarCantidad y etiquetaBuscarPrecio con estilos de fuente y alineaciones personalizados.

-------------------------------------------------------------------------------------------------------------------------------------------------------

![Paquete 14](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/d5fc1096-9377-4ada-8e47-4031ae3a35f8)

Se agregan los elementos restantes para el panel de listar.

Se crea el botón botonRegresar con el texto "Regresar". Luego, se agregan las etiquetas etiquetaBuscarNombre, etiquetaBuscarCategoria, etiquetaBuscarCantidad y etiquetaBuscarPrecio, así como el botón botonRegresar, al panel panelBuscarInferior.

Se actualiza el panel panelBuscar agregando los paneles panelBuscarSuperior y panelBuscarInferior.

Luego, se crea el panel panelListar con un diseño de BorderLayout.

Se configura el área de texto areaTextoListar como no editable, con fondo y estilo de fuente personalizados.

Se crea el objeto scroll7 como un JScrollPane que contiene el área de texto areaTextoListar, con barras de desplazamiento verticales.

Finalmente, se crea el botón botonRegresarListar con el texto "Regresar". El área de texto y el botón se agregan al panel panelListar con las respectivas ubicaciones en el BorderLayout.

FIN DE LA DOCUMENTACIÓN