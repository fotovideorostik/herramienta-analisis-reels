[readme_del_repositorio_github.md](https://github.com/user-attachments/files/36218518/readme_del_repositorio_github.md)
<div align="center">

# 🎬 Herramienta de análisis de Reels

**Plataforma web autocontenida para extraer, revisar, etiquetar y sincronizar Reels de Instagram desde chats de WhatsApp directamente sobre `manifest.json` en GitHub Pages.**

[![Abrir App en GitHub Pages](https://img.shields.io/badge/Abrir_App_en_Vivo-GitHub_Pages-ff7b00?style=for-the-badge&logo=githubpages&logoColor=white)](https://fotovideorostik.github.io/herramienta-analisis-reels/)
[![Base de Datos](https://img.shields.io/badge/Base_de_Datos-manifest.json-151311?style=for-the-badge&logo=json&logoColor=ff7b00)](#-estructura-del-repositorio)
[![Filtro Activo](https://img.shields.io/badge/Filtro_Automático-SIT_Granollers-292522?style=for-the-badge&logo=instagram&logoColor=ff7b00)](#-extractor-de-chats-de-whatsapp)

</div>

---

## 🌐 Acceso directo

* **Aplicación desplegada:** <https://fotovideorostik.github.io/herramienta-analisis-reels/>
* **Archivo de persistencia:** `manifest.json` (rama `main`)

---

## ✨ Características principales

| Módulo | Descripción |
| :--- | :--- |
| **🔄 Persistencia en GitHub** | Lectura y escritura directa contra la API de contenidos de GitHub mediante un *Personal Access Token (PAT)*, con cola de guardado optimista en segundo plano y respaldo en `localStorage`. |
| **🔐 Control de Roles** | Separación entre **Invitado** (consulta y filtrado de solo lectura) y **Editor de vídeos** (protegido por contraseña cifrada con `SHA-256` en `manifest.json`). |
| **💬 Parser de WhatsApp (`.txt`)** | Extrae enlaces de Instagram Reels (`/reel/` y `/reels/`), excluye automáticamente los asociados a **SIT Granollers** (`@sitgranollers`) y respeta los registros previos sin duplicar ni sobrescribir notas. |
| **🎥 Reproductor Studio** | Visor integrado adaptable a modo oscuro y claro con acentos `#ff7b00`, control de confort visual (*Brillo*) y carga diferida (*lazy-loading*). |
| **📊 Métricas y Ordenación** | Autodetección silenciosa de *Me gusta* y *Visitas* para ordenar por **Más likes**, **Más visitas**, **Reciente a antiguo**, **Antiguo a reciente**, **Comentados primero** o **Sin comentar primero**. |

---

## 🗂️ Vistas y pestañas de trabajo

* **🎞️ Reviews:** Muestra exclusivamente los Reels pendientes de comentar. Al guardar una nota (`Guardar comentario` o `Ctrl + Enter`), pasan automáticamente a *Comentados*.
* **✅ Comentados:** Colección filtrada de Reels que ya disponen de análisis o notas del editor.
* **🗄️ Todos los Reels:** Base de datos completa activa con buscador instantáneo, filtrado múltiple por etiquetas y ordenación avanzada.
* **📦 Eliminados:** Archivo discreto en el extremo derecho de la barra donde se conservan los Reels retirados de las vistas principales, con opción de restauración en un clic.

---

## 🚀 Puesta en marcha y configuración de GitHub

### 1. Activar GitHub Pages
1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment → Source**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/ (root)`.

### 2. Generar un Personal Access Token (PAT)
1. Dirígete a [**GitHub Personal Access Tokens (Fine-grained)**](https://github.com/settings/personal-access-tokens).
2. En **Repository access**, marca **Only select repositories** → `fotovideorostik/herramienta-analisis-reels`.
3. En **Permissions → Repository permissions**, configura:
   * **Contents:** `Read and write` *(GitHub habilitará automáticamente Metadata: Read-only)*.

> [!IMPORTANT]
> Si el token solo tiene permisos de lectura, GitHub devolverá el aviso `Resource not accessible by personal access token` al intentar guardar comentarios o importar chats.

### 3. Conectar la llave en la aplicación
1. Entra en <https://fotovideorostik.github.io/herramienta-analisis-reels/>.
2. Pulsa el botón **GitHub** en la barra superior e introduce tu token PAT (se guarda únicamente en el `localStorage` local de tu navegador).

---

## 🔑 Acceso como Editor de vídeos

1. Pulsa el botón **Invitado** en la cabecera superior para abrir el panel **Control de Acceso y Roles**.
2. Introduce la contraseña de editor configurada en `manifest.json` (valor inicial por defecto: `0ZERO`).
3. Una vez autenticado como **Editor**, se habilitarán:
   * El botón **Importar** para subir archivos `_chat.txt` de WhatsApp.
   * La edición y autoguardado de notas en cada Reel.
   * La creación y asignación de etiquetas personalizadas.
   * El archivo y restauración de Reels.

> [!TIP]
> Puedes cambiar la contraseña del editor en cualquier momento desde el propio modal **Control de Acceso y Roles**; el nuevo hash `SHA-256` se guardará automáticamente en `manifest.json`.

---

## 📁 Estructura del repositorio

```text
herramienta-analisis-reels/
├── index.html      # Aplicación web completa (UI, reproductor, parser de WhatsApp y cliente API GitHub)
├── manifest.json   # Base de datos persistente con Reels, notas, etiquetas y hash de seguridad
└── README.md       # Documentación del proyecto
```
