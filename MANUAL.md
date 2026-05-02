# Guía Maestra: Chrome Extension Boilerplate (React + TypeScript)

Este repositorio es una base sólida y moderna para desarrollar extensiones de Chrome utilizando **React 18**, **Webpack 5**, y **TypeScript**. Esta guía te enseñará a configurar y utilizar cada parte del proyecto para maximizar tu productividad.

---

## 🚀 1. Configuración Inicial

Antes de empezar, asegúrate de tener instalado [Node.js](https://nodejs.org/).

1. **Instalar dependencias:**
   ```bash
   npm install
   ```

2. **Solucionar vulnerabilidades (Opcional pero recomendado):**
   Ya hemos actualizado las dependencias clave, pero siempre puedes verificar con:
   ```bash
   npm audit fix
   ```

---

## 🛠️ 2. Comandos Disponibles

### `npm start` (Entorno de Desarrollo)
Este es el comando más potente para el día a día.
- **Qué hace:** Levanta un servidor de desarrollo (`webpack-dev-server`) en el puerto 3000.
- **Hot Reload:** Cada vez que guardes un archivo en `src`, la extensión se recompilará automáticamente.
- **Importante:** La primera vez que lo uses, debes cargar la carpeta `build` en Chrome (ver sección 4).

### `npm run build` (Preparar para Producción)
- **Qué hace:** Crea una versión optimizada y minificada de tu extensión en la carpeta `build`.
- **Extra:** Genera un archivo `.zip` en la carpeta `zip/` listo para subir a la Chrome Web Store.

### `npm run prettier`
- **Qué hace:** Formatea automáticamente todo tu código siguiendo las reglas del archivo `.prettierrc`. Mantén tu código limpio sin esfuerzo.

---

## 📂 3. Estructura del Proyecto: ¿Dónde va cada cosa?

El boilerplate está organizado por "puntos de entrada" (entry points) de una extensión:

- **`src/pages/Popup`**: Es la ventana que aparece al hacer clic en el icono de la extensión.
- **`src/pages/Options`**: La página de configuración de tu extensión (clic derecho en el icono -> Opciones).
- **`src/pages/Background`**: El script que corre por detrás. Ideal para manejar eventos del navegador, alarmas o comunicación persistente.
- **`src/pages/Content`**: Scripts que se inyectan directamente en las páginas web que visita el usuario. Úsalo para modificar el DOM de sitios externos.
- **`src/pages/Newtab`**: Si quieres que tu extensión reemplace la página de "Nueva Pestaña" de Chrome.
- **`src/pages/Devtools`**: Si tu extensión añade herramientas a la consola de desarrollador (F12).

---

## 🔌 4. Cómo ver tu extensión en Chrome

1. Abre Chrome y ve a `chrome://extensions/`.
2. Activa el **"Modo de desarrollador"** (Developer mode) en la esquina superior derecha.
3. Haz clic en **"Cargar extensión sin empaquetar"** (Load unpacked).
4. Selecciona la carpeta `build` que está en la raíz de este proyecto.

---

## 💡 5. Consejos para "Sacarle el Máximo Provecho"

### A. Uso de TypeScript
El proyecto está configurado para TypeScript. Si quieres crear un nuevo componente, usa la extensión `.tsx`. Esto te dará autocompletado y detección de errores antes de ejecutar el código.

### B. Variables de Entorno
Puedes usar `process.env.NODE_ENV` en tu código para ejecutar lógica diferente en desarrollo o producción:
```javascript
if (process.env.NODE_ENV === 'development') {
  console.log('Debug info...');
}
```

### C. Modificar el Manifiesto
No edites directamente el `version` o `description` en `src/manifest.json`. El boilerplate los toma automáticamente de tu `package.json` durante el build. Así solo tienes un lugar donde actualizar la información.

### D. Carga de Imágenes y Activos
Si añades imágenes a `src/assets/img/`, asegúrate de que estén referenciadas en `webpack.config.js` si quieres que se copien automáticamente a la carpeta de build.

### E. Estilos con SASS/SCSS
El proyecto soporta SASS de fábrica. Puedes importar archivos `.scss` directamente en tus componentes de React para usar variables, mixins y nesting.

---

## ⚠️ 6. Solución de Problemas Comunes

- **"No veo los cambios al guardar":** Asegúrate de que `npm start` esté corriendo. A veces, Chrome requiere que hagas clic en el icono de "Actualizar" (flecha circular) en la página de `chrome://extensions/` si el cambio es en el Background script.
- **Error de puerto ocupado:** Si el puerto 3000 está en uso, puedes cambiarlo en `utils/env.js`.

---
*Manual generado para maximizar el flujo de trabajo con Chrome Extension Boilerplate.*
