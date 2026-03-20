# FotoProtector · Proyecto Soludable

**Algoritmo clínico de recomendación de fotoprotector para profesionales sanitarios**

Desarrollado por [doncel project](mailto:doncel.project@gmail.com) para el **Proyecto Soludable** del Hospital Universitario Costa del Sol · Junta de Andalucía

---

## 🛡️ Descripción

Aplicación web progresiva (PWA) que guía al profesional sanitario a través de un algoritmo clínico de 8 pasos para recomendar el fotoprotector más adecuado para cada paciente, basado en el protocolo del Proyecto Soludable (HUCS).

**Pasos del algoritmo:**
1. 🩺 Antecedentes oncológicos cutáneos
2. 🌞 Fototipo cutáneo (Escala de Fitzpatrick)
3. 🏖️ Tipo de exposición solar
4. 🧬 Patología cutánea asociada
5. 💊 Medicación fotosensibilizante
6. 👶 Grupo de edad
7. 🧴 Tipo de piel
8. 🧠 Factores de adherencia

**Salida:** SPF recomendado + tipo de filtro + textura + características + frase lista para farmacia.

---

## ⚙️ Configuración

Edita el archivo **`config.js`** directamente en GitHub para cambiar:

```js
const CONFIG = {

  // 🔑 Clave de acceso a la app — CÁMBIALA AQUÍ
  ACCESS_KEY: "soludable2025",

  // 📧 Email de contacto visible en la pantalla de inicio
  CONTACT_EMAIL: "doncel.project@gmail.com",

  // 🏷️ Versión
  VERSION: "1.0.0"

};
```

> ⚠️ **Para cambiar la clave:** edita `ACCESS_KEY` en `config.js`, haz commit y el cambio se aplica de inmediato en la web desplegada.

---

## 🚀 Despliegue en Netlify

### Opción A — Drag & Drop (más rápido)
1. Ve a [netlify.com/drop](https://netlify.com/drop)
2. Arrastra la carpeta del proyecto completa
3. Listo — obtienes una URL pública en segundos

### Opción B — Conectar con GitHub (recomendado)
1. Sube este repositorio a GitHub
2. En Netlify: **New site → Import from Git**
3. Selecciona el repositorio
4. Build command: *(dejar vacío)*
5. Publish directory: `.` *(raíz)*
6. **Deploy site**

Cada vez que edites `config.js` en GitHub (p.ej. para cambiar la clave), Netlify redespliega automáticamente.

---

## 📱 Instalación como PWA (iOS)

1. Abre la URL en Safari
2. Toca el botón **Compartir** ↑
3. Selecciona **"Añadir a pantalla de inicio"**
4. La app funciona sin conexión

---

## 🗂️ Estructura del proyecto

```
fotoprotector-soludable/
├── index.html          ← App completa
├── config.js           ← ⚙️ CONFIGURACIÓN EDITABLE
├── manifest.json       ← PWA manifest
├── sw.js               ← Service Worker (offline)
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon.svg
└── README.md
```

---

## 🌡️ Índice UVI

La app puede consultar el índice UV en tiempo real de la ubicación del usuario mediante la API pública de [Open-Meteo](https://open-meteo.com/) (sin coste, sin API key). El usuario debe conceder permiso de geolocalización. Este dato es **opcional** y complementa la recomendación del algoritmo.

---

## ⚕️ Aviso legal

Herramienta de apoyo para **profesionales sanitarios**. No sustituye el juicio clínico individual ni la valoración dermatológica especializada.

---

**Proyecto Soludable** · Hospital Universitario Costa del Sol · Junta de Andalucía  
[soludable.hcs.es](https://soludable.hcs.es) · Desarrollado por **doncel project**
