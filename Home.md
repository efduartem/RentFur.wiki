Welcome to the RentFur wiki!

Codificación
* Por sugerencia del profesor para el sistema en cuestión no es muy necesario complicarse con los codigos para las entidades que se van a manejar (mobiliarios, clientes, proveedores) ya que especialmente en cuanto a los mobiliarios no hay demasiada diversificacion y cantidad de items, como podrian llegar a ser articulos de farmacia o ferreterias, donde los articulos pueden llegar a ser muchos y es necesario clasificarlos por mas de un criterio, que en nuestro caso es solo por "familias".
* En base a eso, para crear los codigos solo vamos a utilizar secuencias, y eso implica que por cada tabla que tengamos y necesiten codigo, vamos a crear una secuencia igual al que solemos crear para los "id" pero poniendo la palabra "code" antes de "seq".
* Luego para insertar el codigo durante la creacion hacemos esto en la sentencia "insert":
   "insert into tabla (id, code) values (nextval('tabla_seq'), LPAD(nextval('table_code_seq')::text, 4, '0'))"
* Con eso se ejecuta la secuencia y se agregan ceros a la izquierda hasta que el string sea de longitud 4.


Obs.: Teniendo en cuenta esto, es necesario crear las sequencias "code" para las tablas que ya se tienen: furniture, furniture_family, subject. Los cambios en la programacion que sean necesario me encargo yo y luego te paso, lo importante es que a partir de ahora sigas esta regla para lo que tenes asignado --> "Crear Usuarios".

**Crear Usuarios.**\n
1. Paquete: rentFur.user\n
2. Clases:\n
   a. UserController\n 
   b. UserCreate

Obs.: Para asignar el cargo (position) vas a necesitar tener ya unos cargos creados. Por el momento podes crearlos por Base de Datos nomas y en tu vista de creación de usuarios debes consultar "position" para asignar el cargo vía "ComboBox"