# Socket 
La mejor forma de sincronizar dos jugadores es mediante un socket, esta solo sincroniza no se encarga de la logica del juego ni de mover piezas. <br>
## Arquitectura minima correcta <br>
<img width="146" height="192" alt="image" src="https://github.com/user-attachments/assets/2b2cc044-436b-416e-b35f-4b337d3016a9" /> <br>
## Que se va implementar
✅ Conectar usuarios <br>
✅ Crear una sala <br>
✅ Unirse a una sala <br>
✅ Enviar movimientos <br>
✅ Recibir movimientos <br>
✅ Detectar desconexión <br>

## 1. Instalar Socket.IO
Dentro del proyecto ejecutamos, `npm install socket.io socket.io-client`

## 2. Crear una estructura Simple 
<img width="210" height="290" alt="image" src="https://github.com/user-attachments/assets/7fb00bce-abfe-4a3a-8d2a-9d9f4a63e2ab" /> <br>
Idea general <br>
`route.js`, crea el servidor socket <br>
`socket.js` conecta el fronted al socket <br>
`ChessRoom.jsx`, probamos la conexion entre jugadores

## 3. Crear servidor de Socket.IO
Archivo: `src/app/api/socket/route.js`
El codigo estara comentado para entender su estructura

## 4. Crear cliente Socket 
Archivo: `src/lib/socket.js`

