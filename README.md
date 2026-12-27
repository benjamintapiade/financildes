# Financildes

App de gestión financiera personal, instalable como PWA en Android.
Offline-first: los datos viven en el teléfono (localStorage). Oscura, en escala de grises.

## Qué incluye
- **Gastos, ingresos, transferencias, ajustes y deudas**, todos editables y eliminables (con Deshacer).
- **Categorías y tarjetas** personalizables. Débito no baja de $0; crédito permite negativo.
- **Dona** por categoría, filtros por periodo, saldos Disponible y Patrimonio.
- **Deudas con personas**: Me debe, Me pagó, Le debo.
- **Búsqueda** en todo el historial por categoría, nota, persona, tarjeta o monto.
- **Respaldo**: Gestionar → Respaldo, para exportar e importar todos los datos en un archivo.

> Pendiente: Google Sheets, gastos automáticos por confirmar, presupuestos y recurrentes.

## Cómo desplegarlo en GitHub Pages (HTTPS gratis)

1. Crea un repositorio nuevo en GitHub, por ejemplo `financildes`.
2. Sube **todos** estos archivos a la raíz del repo (no dentro de una subcarpeta):
   `index.html`, `manifest.json`, `service-worker.js`,
   `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `favicon.png`.
3. En el repo: **Settings → Pages**.
4. En “Build and deployment”, Source: **Deploy from a branch**.
   Branch: `main` (o `master`), carpeta: `/ (root)`. Guarda.
5. Espera ~1 minuto. GitHub te dará una URL tipo
   `https://TU-USUARIO.github.io/financildes/`.
6. Abre esa URL en **Chrome** en tu Samsung.
7. Menú (⋮) → **Agregar a pantalla de inicio** / **Instalar app**.
   Quedará con su ícono y se abrirá a pantalla completa, funcionando offline.

## Notas técnicas
- Los datos se guardan en `localStorage` del navegador donde la instales.
  Es local a ese dispositivo/navegador (la sincronización entre los hasta 4
  usuarios llegará con Google Sheets en el Paso 3).
- Si actualizas los archivos en GitHub, **sube el número de versión** en
  `service-worker.js` (`const CACHE = 'financildes-v7'`, etc.) para forzar que
  el teléfono tome la versión nueva.
- No requiere cuenta, login ni conexión para funcionar.

## Probarlo antes de subir
Como las PWA necesitan HTTPS para instalarse, no basta con abrir el archivo
suelto. Para probar en tu computador puedes levantar un servidor local:
```
python3 -m http.server 8000
```
y abrir `http://localhost:8000`. (La instalación como app igual conviene
probarla ya en el teléfono vía la URL de GitHub Pages.)
