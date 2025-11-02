# Mi Día Unificado Plus

App de productividad modular con diseño claro, accesos rápidos y funciones offline. Incluye agenda, notas, lista de compra con comparador de precios y finanzas personales.

---

## 🧩 Módulos incluidos

- **Pantalla principal**: accesos rápidos a todos los módulos
- **Agenda**: tareas por fecha, guardado local
- **Notas rápidas**: editor con etiquetas y búsqueda
- **Lista de compra**: productos + comparador de precios entre Consum, Mercadona, Aldi y Lidl
- **Finanzas**: ingresos/gastos por categoría + gráficas

---

## 🛠️ Cómo montar el proyecto

1. Abre Visual Studio Code o tu editor favorito.
2. Crea una carpeta y copia los archivos:
   - `index.html`, `agenda.html`, `notas.html`, `lista.html`, `finanzas.html`
   - `style.css`, `README.md`
3. Abre `index.html` en el navegador para probar.

---

## 🔐 Guardado de datos

- Todos los módulos usan `localStorage` para guardar datos offline.
- Puedes conectar Firebase o IndexedDB para sincronización en la nube.

---

## 📊 Comparador de precios

- Los precios se generan aleatoriamente como ejemplo.
- Puedes actualizarlos manualmente o usar scraping con Puppeteer/Playwright.
- Fuentes recomendadas:
  - [Mercadona](https://www.mercadona.es)
  - [Consum](https://www.consum.es)
  - [Aldi](https://www.aldi.es)
  - [Lidl](https://www.lidl.es)

---

## 📱 Publicar como PWA

1. Añade `manifest.json` y `service-worker.js`
2. Configura el `manifest.json` con nombre, icono y colores
3. Registra el service worker en `index.html`
4. Sube el proyecto a GitHub Pages o Netlify

---

## 📦 Convertir en APK

1. Usa [PWABuilder](https://www.pwabuilder.com/)
2. Sube tu PWA y genera el APK
3. Prueba en Android y publica si lo deseas

---

## ✨ Personalización

- Cambia colores en `style.css`
- Añade módulos nuevos (ej. hábitos, recetas, recordatorios)
- Mejora accesibilidad y rendimiento

---

## 📧 Contacto

Este proyecto está diseñado para uso personal y educativo. Puedes adaptarlo libremente.