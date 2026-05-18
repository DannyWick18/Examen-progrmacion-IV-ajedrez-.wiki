# 1. Instalar dependencias
`npm install mysql2 jsonwebtoken bcryptjs cookie` <br> <br>

De esta de manera instalamos la libreria necesaria para relaizar consultas MySQL (`mysql2`). <br>

`jsonwebtoken` sirve para crear y validar JWT(JSON Web Token), lo que permite un token que guarda informacion del usuario. <br>

`bcryptjs` sirve para criptar las password ya que nunca se deben guardar password en texto plano esto protege a los usuarios si la base de datos es hackeada. <br>

`cookie` ayuda a crear y manejar cookies, las cookies son pequennos datos guardados en el navegador. <br>

 <br> 
<img width="301" height="176" alt="Screenshot from 2026-05-17 19-16-28" src="https://github.com/user-attachments/assets/494b1d3d-21df-42f2-bb29-c8c1dae91ac7" />


# 2. Crear las varaibles de entorno 
`.env.local`, esto para realizar correctamente la conexion a la base de datos y evitar filtrar passwords. <br> <br>
<img width="301" height="176" alt="Screenshot from 2026-05-17 19-24-10" src="https://github.com/user-attachments/assets/8cc832fd-5f3a-466d-95fb-522e0dbdd64b" /> <br> <br>
`JWT_SECRET`, es la clave secreta para firmar tokens, esto nos permite evitar que alguien nos falsifique tokens.


# 3. Creamos la base de datos
El codigo necesario para crear la base de datos ya se encuentra en repositorio con el nombre `db.sql`

# 4. Creacion del archivo encargado a la conexion con MySQL
Archivo: `src/lib/db.js` <br>
La explicacion del codigo se encuentra comentado en el archivo 

# 5. Crear usuario de prueba en la base de datos 
Para crear un hash de prueba podemos utilizar en la bash el siguiente codigo: <br>
`node` <br>
Dentro de esta terminal hacemos: <br>
`const bcrypt = require("bcryptjs")` <br>
`bcrypt.hashSync("123456", 10)` <br>
Copiamos el resultado que sera el hash para insentar el usuario en la base de datos <br>

<img width="329" height="177" alt="image" src="https://github.com/user-attachments/assets/4a2c7e7c-93a7-4143-8c67-4552b9b6e4ad" />


# 6. Servicio de autenticacion
Archivo: `src/services/authService.js`, se encarga de manejar la logica del login, validar usuario, validar password, validar genrar JWT. <br>
La explicacion del codigo se encuentra comentado en el archivo. <br>
<img width="181" height="186" alt="image" src="https://github.com/user-attachments/assets/2274d941-9234-43f5-bf3a-03fea776ee7d" />

# 7. API Login 
Archivo: `src/app/api/login/route.js`, <br>
La explicacion del codigo se encuentra comentado en el archivo. <br>
<img width="125" height="204" alt="Screenshot from 2026-05-17 21-08-24" src="https://github.com/user-attachments/assets/e7c45821-52ed-49b2-a808-7cfcb5e7fd19" />

# 8. Pagina login 
Archivo: `src/app/login/page.js`, desde este archivo se llama el componente LoginForm.jsx que contiene la el fronted y estilos del formulario 

# Finalmente tenemos todo el proceso donde se ejecuta la peticion y la respuesta
<img width="188" height="434" alt="image" src="https://github.com/user-attachments/assets/d0309b5f-ac26-4a8b-a327-0a5936bf5efc" /> <br>  <br>
Luego regresa: <br>
<img width="164" height="269" alt="image" src="https://github.com/user-attachments/assets/502a5b9b-9020-404a-ae21-698a1cc84ef8" />


