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