# NIKE ONE · Prototipo web universitario

**Proyecto de Consumidor Digital · Equipo Nike (Alan Emiliano Carmona Bobadilla y Oscar Jiménez Pavón).**

Esta es una aplicación web **de demostración académica** basada en el concepto de súper app Nike One diseñado en las Fases 1 a 4. No está afiliada a Nike, Spotify ni Yaniv. La colaboración con Spotify y el reto con Yaniv son **propuestas del proyecto**, no acuerdos reales.

## Cómo abrir en Visual Studio Code

1. Descomprime la carpeta `Nike_One_Web` en tu computadora.
2. Abre **Visual Studio Code** y selecciona **Archivo > Abrir carpeta**.
3. Elige la carpeta `Nike_One_Web`.
4. Abre `index.html` en el navegador. También puedes instalar la extensión **Live Server** y hacer clic en **Go Live**.
5. Haz clic en los apartados de la barra izquierda para probar todo el prototipo.

No necesita instalar Node.js, React, librerías ni bases de datos. Funciona sin internet, excepto los botones que abren búsquedas en Spotify.

## Archivos

- `index.html`: estructura HTML.
- `styles.css`: colores, tipografía, diseño y versión adaptable a celular.
- `app.js`: secciones, datos de ejemplo y toda la interactividad.
- `assets/favicon.svg`: ícono del prototipo.

## Apartados que puedes demostrar

- **Inicio:** saludo personalizado, puntos, progreso semanal, reto, sugerencias, Yaniv y Spotify.
- **Shop:** 9 productos ilustrativos con categorías, búsqueda, favoritos, tallas, personalización `Nike By You`, carrito, código `YANIVONE` y pedido simulado.
- **Train:** 6 rutinas, cronómetro, registro de sesiones y +50 puntos por entrenamiento.
- **Challenges:** 5 retos, entre ellos 5K Together, reto de Yaniv y Move to the Beat, con puntos, progreso y ranking de ejemplo.
- **Community:** publicaciones, me gusta, actividades y recordatorios locales.
- **Membership:** puntos, recompensas y códigos de ejemplo.
- **Move to the Beat:** Running, Gym, Football y Recovery, con búsquedas de Spotify.
- **Panel de campaña:** métricas ficticias de la Fase 3 y escenario de mejora para Yaniv.
- **Mi perfil y privacidad:** nombre, deporte, objetivo, consentimientos opcionales, exportación y reinicio.

## Cómo probarlo para tu exposición

1. En **Train**, abre una rutina y presiona **Guardar entrenamiento**: la barra de progreso y los puntos cambian.
2. En **Challenges**, únete al reto `Tu semana en 3` y reclama puntos si ya completaste tres sesiones.
3. En **Shop**, agrega un producto y escribe `YANIVONE` en el carrito: aparece el descuento de prueba.
4. En **Community**, publica algo y dale me gusta. Solo se guarda en tu navegador.
5. En **Membership**, usa tus puntos para canjear un beneficio de muestra.
6. En **Panel de campaña**, enseña la comparación entre el escenario original y la meta de Yaniv.

## Limitaciones y privacidad

Esta es una demo que guarda el progreso en `localStorage` de tu navegador. No se conecta a un servidor ni tiene usuarios reales, pagos reales, inventario ni mensajería entre dispositivos. Los botones de Spotify solamente abren búsquedas en el sitio de Spotify. Puedes borrar o exportar los datos desde **Mi perfil y privacidad**.

Las fotos de productos se sustituyeron por ilustraciones SVG integradas para que el proyecto funcione también sin conexión. Los nombres y precios son solo referencias educativas.
