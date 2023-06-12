A partir de aquí se documentara el paquete Modelo en la cual se hizo la clase "Dulce.java"

![inciio](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/ce78606d-d082-4d2b-9fa2-9baf8146f09a)
El código proporcionado es de la clase llamada "Dulce" en el paquete "Modelo". A continuación se presenta una descripción de cada componente del código:

![inicio-1](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/e9e403d3-8002-4e0b-87b0-f09ce6657432)

El código comienza con la declaración del paquete "Modelo" y las importaciones necesarias. Se importa la clase ArrayList del paquete java.util y la clase JOptionPane del paquete javax.swing. Estas importaciones permiten utilizar las clases correspondientes en el código.

![inicio-2](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/98cc69ec-e1b2-4cf5-a9d2-92ce7d189228)

-Se define la clase Dulce, que es una clase pública. Esta clase representa un objeto de tipo dulce. Se declara una variable de instancia llamada lista_dulces que es un ArrayList de objetos de tipo Dulce. Esta lista se utiliza para almacenar una colección de objetos de tipo Dulce. 

-Se definen las variables de instancia nombre, categoria, cantidad, precio y codigo. Estas variables representan los atributos de un objeto de tipo Dulce y son de tipo String, String, short, short y String respectivamente. 

-Por último se define el constructor de la clase Dulce. El constructor acepta los valores iniciales de nombre, codigo, categoria, cantidad y precio y los asigna a las variables de instancia correspondientes.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![inicio-3](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/881e3614-6704-4970-8f18-1ec203aa0c5a)

Se agregan métodos getter y setter para cada variable de instancia de la clase Dulce. Aquí está la documentación correspondiente para cada método:

![inicio-4](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/808c80ab-44df-411a-ab9c-3de285228e61)

Este es un constructor vacío adicional que no acepta ningún parámetro. Permite crear instancias de la clase Dulce sin proporcionar valores iniciales para sus variables de instancia.

![inicio-5](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/14fbba80-fad2-460d-b878-82f9b5cc50b2)

Este método getter (getCodigo()) devuelve el valor de la variable de instancia codigo. Retorna una cadena de texto que representa el código del dulce y su método setter (setCodigo()) establece el valor de la variable de instancia codigo. Toma una cadena de texto como argumento y asigna ese valor a la variable de instancia codigo.

![inicio-6](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/cbb94c89-6342-4e16-9b0b-5b0399e97ff6)

Este método getter (getNombre()) devuelve el valor de la variable de instancia nombre. Retorna una cadena de texto que representa el nombre del dulce.

Y el otro método setter (setNombre()) establece el valor de la variable de instancia nombre. Toma una cadena de texto como argumento y asigna ese valor a la variable de instancia nombre.

![inicio-7](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/79e0e2d8-2aea-4e48-bdfb-5b625c06a258)

Este método getter (getCategoria()) devuelve el valor de la variable de instancia categoria. Retorna una cadena de texto que representa la categoría del dulce.

Y el otro método setter (setCategoria()) establece el valor de la variable de instancia categoria. Toma una cadena de texto como argumento y asigna ese valor a la variable de instancia categoria.

![inicio-8](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/8150a44c-3746-45fe-a9fe-944075869460)

Este método getter (getCantidad()) devuelve el valor de la variable de instancia cantidad. Retorna un valor de tipo short que representa la cantidad del dulce.

Y el otro método setter (setCantidad()) establece el valor de la variable de instancia cantidad. Toma un valor de tipo short como argumento y asigna ese valor a la variable de instancia cantidad.

![inicio-9](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/359621f0-90cd-4855-b683-6c97a95500a9)

Este método getter (getPrecio()) devuelve el valor de la variable de instancia precio. Retorna un valor de tipo short que representa el precio del dulce.

Y el otro método setter (setPrecio()) establece el valor de la variable de instancia precio. Toma un valor de tipo short como argumento y asigna ese valor a la variable de instancia precio.

--------------------------------------------------------------------------------------------------------------------------------------------------------

![inicio-10](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/1849fe44-dce0-4a70-9c97-97f9cf9210c2)

Para finalizar con la documentación de la clase "Dulce.java" se incluyen los últimos métodos de la misma. A continuación se describe cada uno de ellos:

![inicio-11](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/79621384-ded1-4aaf-99bb-580a483e1758)

Este método llamado MostrarDatos() construye y devuelve una cadena de texto que contiene los datos del dulce. La cadena de texto incluye el nombre, código, precio, categoría y cantidad del dulce. Los valores se obtienen utilizando los métodos getter correspondientes. La cadena de texto generada se guarda en la variable texto y luego se retorna.

![inicio-12](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/079f6193-0bc2-415a-a5d2-6565303df758)

Este método getter (getLista_dulces()) devuelve la lista de dulces (ArrayList) almacenada en la variable de instancia lista_dulces. Permite acceder a la lista de dulces desde fuera de la clase.

Y el otro método setter (setLista_dulces()) establece la lista de dulces (ArrayList) en la variable de instancia lista_dulces. Toma una lista de dulces como argumento y asigna ese valor a la variable de instancia lista_dulces. Permite modificar la lista de dulces desde fuera de la clase.

![inicio-13](https://github.com/AlejandroSierraUV26/mini-laboratorio-3/assets/105499615/99b4bf2c-7add-480f-9d63-d736971378d1)

-El método (psbotonInsertar()) muestra un mensaje emergente usando JOptionPane que indica que el botón de inserción ha sido presionado. En este caso, simplemente muestra un mensaje en una ventana emergente.

-El método (psbotonActualizar()) muestra un mensaje emergente usando JOptionPane que indica que el botón de actualización ha sido presionado. En este caso, simplemente muestra un mensaje en una ventana emergente.

-El método (psbotonEliminar()) muestra un mensaje emergente usando JOptionPane que indica que el botón de eliminación ha sido presionado. En este caso, simplemente muestra un mensaje en una ventana emergente.

-El método (psbotonBuscar()) muestra un mensaje emergente usando JOptionPane que indica que el botón de búsqueda ha sido presionado. En este caso, simplemente muestra un mensaje en una ventana emergente.

-El método (psbotonListar()) muestra un mensaje emergente usando JOptionPane que indica que el botón de listado ha sido presionado. En este caso, simplemente muestra un mensaje en una ventana emergente.

FIN DE LA DOCUMENTACIÓN