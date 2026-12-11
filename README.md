🎬 Herramienta de análisis de Reels

Aplicación web autocontenida (single-file) diseñada para GitHub Pages que permite importar historiales de chat de WhatsApp, extraer automáticamente enlaces de Reels de Instagram, clasificarlos mediante etiquetas personalizadas, añadir notas de edición y sincronizar toda la base de datos de forma persistente en un archivo manifest.json dentro de este repositorio.

🌐 Despliegue activo: https://fotovideorostik.github.io/herramienta-analisis-reels/

✨ Características principales

Persistencia directa en GitHub (manifest.json): Lectura y escritura directa contra la API de contenidos de GitHub mediante un Personal Access Token (PAT), con guardado optimista en segundo plano y caché local.

Control de Acceso por Roles (Invitado vs Editor de vídeos):

Invitado: Modo de solo lectura para visualizar, reproducir, buscar y filtrar Reels sin alterar la base de datos.

Editor de vídeos: Acceso protegido mediante contraseña cifrada (SHA-256) almacenada en manifest.json para importar chats, escribir notas, gestionar etiquetas y archivar Reels.

Extractor incremental de chats de WhatsApp (.txt):

Detecta todos los enlaces de Instagram Reels (/reel/... y /reels/...).

Filtra y excluye automáticamente los Reels asociados a SIT Granollers (@sitgranollers).

Actualización no destructiva: Nunca duplica Reels existentes ni sobrescribe comentarios, etiquetas o estados previos al importar un nuevo .txt.

Reproductor integrado y adaptable: Visualización directa de cada Reel dentro de la página con ajuste de brillo/confort visual y soporte completo para modo oscuro y modo claro con acentos #ff7b00.

Autodetección de métricas y ordenación avanzada: Detección automática en segundo plano de Me gusta y Visitas para ordenar por Más likes, Más visitas, Reciente a antiguo, Antiguo a reciente, Comentados primero o Sin comentar primero.

Pestañas organizadas:

Reviews: Reels pendientes de comentar.

Comentados: Reels que ya cuentan con notas del editor.

Todos los Reels: Base de datos completa activa.

Eliminados: Archivo discreto donde se conservan los Reels retirados de las vistas principales con opción de restauración.

🚀 Configuración rápida en GitHub Pages

Activar GitHub Pages:

Ve a Settings → Pages en este repositorio.

En Build and deployment → Source, selecciona Deploy from a branch, elige la rama main y la carpeta / (root).

Crear un Personal Access Token (PAT) en GitHub:

Accede a GitHub Personal Access Tokens (Fine-grained).

Selecciona Only select repositories → fotovideorostik/herramienta-analisis-reels.

En Permissions → Repository permissions, establece Contents en Read and write (GitHub activará automáticamente Metadata: Read-only).

Conectar la aplicación:

Abre la web desplegada, pulsa GitHub en la barra superior e introduce tu token PAT (la llave se almacena exclusivamente en el localStorage de tu navegador).

🔐 Acceso como Editor de vídeos

Pulsa el botón Invitado en la cabecera para abrir el panel Control de Acceso y Roles.

Introduce la contraseña de editor configurada en manifest.json (por defecto inicializada como 0ZERO).

Una vez desbloqueado el modo Editor, puedes actualizar la contraseña cifrada en cualquier momento desde el mismo panel.

📁 Estructura del repositorio

herramienta-analisis-reels/
├── index.html      # Aplicación web completa (UI, reproductor, parser de WhatsApp y cliente API GitHub)
├── manifest.json   # Base de datos persistente con Reels, notas, etiquetas y hash de seguridad
└── README.md       # Documentación del proyecto
