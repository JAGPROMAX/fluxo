# Fluxo · Memoria Portátil del Proyecto

## 1. Identidad y Ecosistema de Carpetas
- **Qué es:** Aplicación y plataforma web de finanzas personales y de negocio adaptada a Venezuela (control multimoneda, tasas y flujo de caja).
- **Mapa de directorios en `C:\dev`:**
  - `C:\dev\fluxo-web`: Sitio web oficial y página de descargas (`index.html`, `img/`, desplegado en GitHub Pages `https://jagpromax.github.io/fluxo/` y Firebase Hosting).
  - `C:\dev\fluxo-release`: Versiones empaquetadas, notas de lanzamiento (`notas*.md`) y binarios listos para distribución.
  - `C:\dev\fluxo-apk-rama`: Rama dedicada a distribución de binarios APK.
  - `C:\dev\fluxo-keys`: **CRÍTICO (Privado)** — Llaves de firma oficiales de Fluxo. Jamás subir a repositorios públicos ni modificar sin autorización explícita.

## 2. Flujo Web y Distribución de APK
- La web en `C:\dev\fluxo-web` presenta las funciones de Fluxo, publica la huella oficial SHA-256 de verificación y enlaza a las descargas oficiales en GitHub Releases (`https://github.com/JAGPROMAX/fluxo/releases`).
- **Estándar Visual:** Modo oscuro moderno y limpio (`diseno-visual-pro`). Todo cambio en `index.html` debe verificarse en vista de escritorio y móvil (Chrome DevTools) antes de publicarse.

## 3. Reglas para el Agente IA
- Responder 100% en español claro y ejecutivo, cerrando cada implementación técnica con la `🎓 Micro-Cápsula:` de 2 líneas.
- No borrar builds anteriores en `fluxo-release` ni tocar `fluxo-keys` sin confirmación explícita de José.
