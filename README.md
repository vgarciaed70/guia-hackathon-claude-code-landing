💥 LAS CRÓNICAS DEL HACKATHON 💥
Número 1: "De Cero a Héroe (Edición Landing Page)" — Edición Completa con Orquestación de Agentes
Una Producción de ED70 Academy · Value Labs



En un mundo donde nadie lee la documentación... un fundador se atrevió a escribir en una ventana negra de terminal... y nació un equipo de IA.

Bienvenido, novato. Hoy te muerde la araña radioactiva. Al final de este hackathon tendrás:

✅ Una landing page en vivo (tu traje de superhéroe — lo que el mundo ve)
✅ Un repositorio en GitHub con un sistema de marca versionado (tu cinturón de herramientas)
✅ Dos rondas de retroalimentación brutal de humanos reales (tu montaje de entrenamiento)
✅ Un escuadrón de agentes de IA que programa mientras tú haces estrategia (tus compañeros de aventura)

La única regla de este universo: todo héroe sigue el mismo ciclo — prompt → generar → revisar → iterar → publicar. Los gadgets cambian. El ciclo nunca.


🗺️ ANTES QUE NADA: Sabe en Qué Universo Estás Parado
La forma #1 en que los principiantes se pierden es no saber DÓNDE escribir algo. Esta guía etiqueta cada paso con el sistema donde ocurre. Aprende estos cinco universos ahora:

Etiqueta
Qué es
Cómo reconocerlo
🌐 [Navegador: claude.ai]
El sitio web de Claude en Chrome/Edge/Safari
Una ventana de chat, como WhatsApp con un genio
🌐 [Navegador: GitHub]
El sitio web de GitHub (github.com)
Páginas web con botones verdes y listas de archivos
⬛ [Terminal]
La ventana negra de comandos en TU computadora
Escribes un comando, presionas Enter, la máquina obedece
🤖 [Sesión de Claude Code]
Claude corriendo DENTRO de tu terminal
La terminal, pero ahora le hablas en español normal
📝 [Editor de texto]
Cualquier app para editar archivos (Bloc de notas, TextEdit, VS Code)
Parece Word, pero para texto plano


⚡ ANILLO DECODIFICADOR CRÍTICO: ⬛ Terminal y 🤖 Sesión de Claude Code se ven idénticos (ambos son la ventana negra) pero se comportan diferente:

En la ⬛ Terminal, escribes comandos exactos como git init. Un error de tecleo = error. La máquina es un robot muy literal.
En una 🤖 Sesión de Claude Code (después de escribir claude y presionar Enter), escribes frases normales como "crea una carpeta y pon mi archivo adentro." Claude descifra los comandos.
Para pasar de Terminal → Claude Code: escribe claude y presiona Enter.
Para pasar de Claude Code → Terminal: escribe /exit y presiona Enter.
Regla de oro: si empieza con / (como /exit, /usage, /design-create), solo funciona DENTRO de una sesión de Claude Code. Si es git ... o npm ..., es un comando de Terminal normal.

Cómo abrir tu Terminal (conocimiento de una sola vez):

Windows: presiona la tecla Windows, escribe PowerShell, presiona Enter. (Usa PowerShell, no "Símbolo del sistema" — se comporta mejor para este taller.)
Mac: presiona Cmd + Espacio, escribe Terminal, presiona Enter.
Verás una ventana casi vacía con un cursor parpadeando. Ese cursor parpadeante es la máquina diciendo "Espero tus órdenes." Cada comando de esta guía: escríbelo, luego presiona Enter para ejecutarlo.


🦸 NÚMERO 1 — HISTORIA DE ORIGEN: Conoce Claude Code y Claude Design
Todo héroe necesita una historia de origen. La tuya empieza en el menú de configuración. Menos dramático que una araña radioactiva, pero con menos gastos médicos.
Viñeta 1: Los Dos Superpoderes (solo lee esto — nada que hacer todavía)


Claude Design 🎨
Claude Code 💻
Identidad secreta
Un lienzo visual en claude.ai/design
Una herramienta dentro de tu terminal que toca tus archivos reales
Superpoder
Chateas → la página se renderiza en vivo → ajustas visualmente
Lee/escribe archivos, corre Git, invoca agentes ayudantes
Debilidad
Tus archivos viven en la nube hasta que exportas
Se ve intimidante; en realidad es un cachorrito
Frase célebre
"Hazlo resaltar."
"Commiteado a main."


🧠 Reality Check de Fundador: Design es donde piensas en píxeles. Code es donde eres dueño del resultado. Los héroes necesitan ambas manos.
Viñeta 2: Ponte el Traje (Setup — ~30 min, hazlo ANTES del hackathon)
A. Fuente de poder — configuración de cuenta
Sistema: 🌐 [Navegador: claude.ai]

Ve a claude.ai e inicia sesión (crea una cuenta gratis si es necesario — un plan Pro de pago es requerido para Claude Code más adelante, así que actualiza ahora si no lo has hecho).
Haz clic en tus iniciales (esquina inferior izquierda) → Settings → Capabilities → asegúrate de que Code execution and file creation esté ENCENDIDO. (Sin capabilities = sin Artifacts = sin superpoderes. Esta es tu mordida de araña.)
Todavía en Settings → Profile → encuentra el cuadro de texto Preferences y pega:

"Soy un fundador construyendo productos web en un hackathon. Explícame las cosas de forma simple, escribe código limpio y responsivo, y siempre dime el siguiente paso."

En tu navegador, visita claude.ai/design una vez para que se active. En planes individuales viene activado por defecto — si ves un lienzo, estás listo.
B. Instala los gadgets
Sistema: ⬛ [Terminal] — ábrela usando las instrucciones de la sección del Anillo Decodificador de arriba.

Escribe cada línea de abajo, presionando Enter después de cada una. Espera a que cada comando termine (el cursor parpadeante regresa) antes de escribir el siguiente:

git --version

✅ Si ves algo como git version 2.43.0 → Git está instalado, continúa.
❌ Si ves command not found → Windows: descárgalo de git-scm.com e instala con todas las opciones por defecto. Mac: la terminal ofrecerá instalarlo — haz clic en "Install" y espera.

node --version

✅ Si ves v18 o superior (ej., v20.11.0) → continúa.
❌ Si no: Sistema: 🌐 [Navegador] — ve a nodejs.org, descarga la versión LTS, instala con todo por defecto, luego cierra y vuelve a abrir tu terminal (necesita reiniciarse para detectar instalaciones nuevas).

De vuelta en la ⬛ [Terminal], preséntate ante la máquina (Git firma tu trabajo con esto — usa tu nombre y correo reales, conserva las comillas):

git config --global user.name "Tu Nombre Heroico"
git config --global user.email "tu@ejemplo.com"

Ahora instala Claude Code (esto descarga la herramienta; puede tardar un minuto e imprimir mucho texto — eso es normal, no es un error):

npm install -g @anthropic-ai/claude-code
C. Construye tu guarida secreta y haz primer contacto
Sistema: ⬛ [Terminal] — escribe cada línea, Enter después de cada una:

mkdir hackathon-hq
cd hackathon-hq
git init

Qué acaba de pasar, en palabras humanas:

mkdir hackathon-hq → creó una carpeta llamada hackathon-hq (es una carpeta real — puedes verla en el Explorador de Archivos / Finder).
cd hackathon-hq → te movió DENTRO de esa carpeta. Todos los comandos ahora suceden ahí.
git init → convirtió la carpeta en un repositorio Git (una carpeta con memoria de cada cambio). Verás Initialized empty Git repository... — eso es éxito.

Ahora invoca a tu compañero:

claude

Tu navegador se abrirá automáticamente pidiéndote iniciar sesión con tu cuenta de Claude. Inicia sesión, aprueba, y regresa a la terminal.
Sistema: 🤖 [Sesión de Claude Code] — ahora estás DENTRO de una sesión de Claude Code. El prompt se ve diferente. Aquí puedes hablar en español normal.
Pruébalo: escribe "saluda y dime en qué carpeta estamos" y presiona Enter. Si Claude responde, estás en la Matrix.
Escribe /exit y presiona Enter para salir (hazlo una vez solo para demostrarte que puedes escapar).
Viñeta 3: El Reglamento (CLAUDE.md — lavado de cerebro, pero ético)
Primero el concepto: CLAUDE.md es un archivo de texto plano que vive en tu carpeta de proyecto. Cada vez que inicias una sesión de Claude Code dentro de esa carpeta, Claude lo lee automáticamente antes de que digas nada — nunca lo ejecutas, nunca lo mencionas. Es la nota pegada dentro del casillero del héroe: define tus reglas UNA VEZ, y cada sesión futura las obedece sin que te repitas.

Sistema: 📝 [Editor de texto] — dos formas de crearlo, elige UNA:

Opción A — La forma para principiantes (recomendada):

Abre el Explorador de Archivos (Windows) o Finder (Mac) y navega a tu carpeta hackathon-hq (usualmente dentro de tu carpeta de usuario).
Abre Bloc de notas (Windows) o TextEdit (Mac — ¡ve a Formato → Convertir a Texto Plano primero!).
Pega el contenido de abajo, luego Archivo → Guardar como → navega a hackathon-hq → nombre de archivo exactamente CLAUDE.md (las mayúsculas importan) → guarda. En Windows, pon "Tipo de archivo" en Todos los archivos para que no lo guarde traicioneramente como CLAUDE.md.txt.

Opción B — La forma del genio flojo: Sistema: 🤖 [Sesión de Claude Code] — en tu terminal, dentro de hackathon-hq, escribe claude, luego dile:

"Crea un archivo llamado CLAUDE.md en esta carpeta con exactamente este contenido:" (y pega el bloque de abajo)

El contenido (de cualquier forma):

# Órdenes del Jefe
- **Rol:** Eres un desarrollador web senior. Yo soy el CEO visionario que señala cosas.
- **Colores de Marca:** Azul Marino `#0A2342` y Verde Neón `#39FF14`. Cualquier otro color y lloro.
- **Vibra:** Enérgica, limpia, mobile-first.
- **Regla:** Muéstrame un plan ANTES de escribir código. Haz commit a Git cuando funcione.

✅ Verifica que el lavado de cerebro funcionó (el momento "ajá"): Sistema: 🤖 [Sesión de Claude Code] — inicia una sesión NUEVA (/exit si estás dentro de una, luego claude otra vez) y pregunta:

"¿Cuáles son mis colores de marca y cuál es la regla sobre los planes?"

Si Claude responde "Azul Marino y Verde Neón" y "mostrar un plan antes de programar" sin que se lo digas en ese mensaje — el archivo funciona. Cada sesión en esta carpeta ahora inicia pre-informada. 💥 ¡KAPOW!


🏗️ NÚMERO 2 — PRIMERA MISIÓN: Construye la Landing Page (Claude Projects)
Concepto: Persistencia de Contexto. Un Project es la memoria de largo plazo de Claude EN EL SITIO WEB — sube tu marca una vez, tus capturas de inspiración después, y cada chat dentro recuerda ambas. (Nota: esta es la versión web de lo que CLAUDE.md hace para la terminal. Misma idea, diferente universo.)

🧠 Reality Check de Fundador: El villano más caro de las startups es construir algo que nadie quiere. Si Claude puede pulverizar tu idea en 5 segundos, el mercado también. Déjalo intentar. Pero también: si le muestras a Claude ejemplos hermosos, construye cosas hermosas. Visión > descripciones con palabras.

Sistema: 🌐 [Navegador: claude.ai] — todo en este Número sucede en el sitio web. Tu terminal puede dormir la siesta. Este Número tiene tres partes: (1) configura el proyecto + activos de marca, (2) investiga y toma capturas de competidores, (3) haz que destrocen tu idea y construye la página.

Ve a claude.ai/projects (o haz clic en Projects en la barra lateral izquierda) → clic en + New Project → nómbralo como tu producto.
Sube tus activos de marca: dentro del proyecto, busca la sección Knowledge (usualmente al lado derecho) → haz clic para agregar archivos → sube un documento (Word, PDF, o texto plano) con: tus códigos de color hex, fuentes, tono de voz, y un párrafo describiendo a tu usuario ideal. ¿No tienes uno? Escríbelo en 5 minutos en cualquier editor — imperfecto le gana a ausente.
Configura las Custom Instructions del Proyecto: en el proyecto, encuentra "Set custom instructions" (en el área de Knowledge/configuración) y pega:

"Actúa como un desarrollador web experto. Usa estrictamente los colores de marca y la voz de los archivos subidos."
Viñeta 2B: Reúne inspiración visual — la fase de investigación
Por qué importa: En lugar de que Claude adivine lo que quieres, muéstraselo. Dedica 15 minutos a navegar competidores, líderes de la industria, y páginas que te parezcan hermosas. Toma capturas de pantalla. Súbelas. Ahora Claude tiene contexto visual, no solo palabras. Esta es la diferencia entre "landing page genérica" y "landing page que parece Stripe con tu marca."

Sistema: 🌐 [Navegador — cualquier navegador, Google, YouTube, etc.]

Abre pestañas nuevas y visita 3-5 sitios web que sean similares a lo que quieres construir O tengan una vibra que te encante. Ejemplos:

Si construyes una landing de startup: mira producthunt.com (recorre los proyectos destacados), o revisa stripe.com, notion.so, figma.com — son intencionalmente hermosos y dignos de estudio.
Si construyes una página de eventos: visita eventbrite.com, sitios de conferencias que admires, páginas de grupos de Meetup.
Si construyes un sitio de curso/academia: mira masterclass.com, sitios de academias competidoras, plataformas de educación en línea.
Si vendes un servicio: visita sitios de agencias, landing pages de SaaS en landingfolio.com (una galería completa de landing pages ordenadas por industria).
Regla de oro: no solo admires — copia. Toma captura de lo que te gusta. Reutilizar buen diseño es como trabajan los profesionales.

Reglas de capturas (para que Claude entienda tu gusto):

Toma una captura de la sección Hero (la parte grande de arriba — lo primero que ves). Ahí es donde las marcas enganchan a la gente, así que es lo más importante.
Toma una captura de una sección que genuinamente te guste (barra de navegación, features, tabla de precios, testimonios, botón CTA, lo que te haya hecho detenerte a mirar).
Toma 2-3 capturas por sitio MÁXIMO. Cantidad ≠ calidad. Cinco buenas capturas le ganan a veinte al azar.
Windows: presiona Impr Pant, pega en Paint, guarda en tu Escritorio. Mac: Cmd + Shift + 4, arrastra el área que quieres, se guarda automáticamente en el Escritorio.
Guárdalas con nombres simples: inspiracion-stripe-hero.png, inspiracion-figma-features.png, inspiracion-notion-nav.png.

Meta: 5-8 capturas en total.

Sistema: 🌐 [Navegador: claude.ai] — de vuelta a tu Proyecto:

Sube las capturas al Knowledge del Proyecto (para que Claude las vea):

En tu proyecto, encuentra Knowledge (panel del lado derecho, usualmente llamado "Attachments" o "Knowledge").
Haz clic en Add files (o busca un ícono de +).
Selecciona todas tus capturas desde tu Escritorio.
Espera a que suban (verás una barra de carga, luego los nombres aparecen en la lista de Knowledge).

✅ Verifica: Las capturas ahora aparecen en la sección Knowledge de tu proyecto. Cuando chatees dentro de este proyecto de ahora en adelante, Claude verá estas imágenes y entenderá: "Ah, quieren un Hero limpio y minimalista con gradiente como Stripe, más una sección de features legible como Notion." En lugar de adivinar, tiene tu gusto integrado.

🧠 Pro tip: Al subirlas, dales nombres con significado. inspiracion-01.png es inútil; inspiracion-stripe-hero-gradiente.png ayuda a Claude a recordar qué te impresionó de cada una.



Inicia un chat DENTRO del proyecto (el cuadro de chat en la página del proyecto mismo — no un chat regular nuevo, o no tendrá la memoria) y ejecuta el combo de dos golpes:

📋 Golpe 1 — La Destrozada (copia y pega en el chat):

"Actúa como un inversionista de startups escéptico y sobrecafeinado. Puedes ver las capturas de inspiración que subí. Lee mi descripción de usuario y mira los ejemplos que me inspiran. ¿Cuál es la razón #1 por la que esta idea fracasa? Encuentra los huecos, luego sugiere UN ajuste que la haga irresistible."

Lee la destrozada. Contraargumenta si no estás de acuerdo — eso está permitido y es sano.

📋 Golpe 2 — La Construcción (mismo chat):

"Ahora genera una landing page de una sola página en HTML/CSS: sección Hero, Agenda, y formulario de Registro. Usa estrictamente Azul Marino #0A2342 y Verde Neón #39FF14. Mira mis capturas de inspiración para la dirección de estilo — quiero esa vibra, pero con mis colores de marca. Limpio, responsivo, sin frameworks."

Claude ahora tiene:

Tus colores de marca y voz (archivos subidos)
Tu gusto de inspiración (capturas)
La descripción de tu idea (el chat)

Esta combinación le gana a un prompt en blanco por 100x. Claude construirá algo que se siente como tu gusto, no genérico.

Claude producirá código en un panel lateral (un Artifact). Ya tienes la v1. Está feílla. Ese es el guion — los héroes no empiezan con el traje cool.


🎨 NÚMERO 3 — EL MONTAJE DE ENTRENAMIENTO: Design + Code + Ronda de Feedback 1
Aquí es donde la página se pone bonita Y consigue un hogar permanente en Git — incluyendo tu sistema de marca como su propio repositorio.
Viñeta 1: Hazla bonita
Sistema: 🌐 [Navegador: claude.ai/design]

En el chat del Número 2, abre el panel del Artifact y haz clic en el botón Copy (arriba a la derecha del panel de código) para copiar tu HTML v1.
Abre una pestaña nueva del navegador → claude.ai/design → crea un proyecto → pega tu HTML y pídele que lo renderice.
Corrige los crímenes contra el diseño usando el chat y comentarios en línea (haz clic directamente sobre un elemento para comentarlo):

"Dale al Hero un gradiente sutil usando nuestros dos colores de marca. Haz que el botón de registro sea imposible de ignorar. ¿Por qué la agenda parece de 1999? Arréglala."

Cuando estés feliz: haz clic en Export → Standalone HTML. Esto descarga UN archivo (usualmente a tu carpeta de Descargas) con todo adentro. ⚠️ Nunca exportes una página web como PDF — el PDF convierte a tu héroe vivo en una estatua de cera. Ningún JavaScript sobrevive.
Prueba el cadáver... digo, el archivo: Sistema: 💻 [Tu computadora] — ve a tu carpeta de Descargas y haz doble clic en el archivo exportado. Se abre en tu navegador. Haz clic en cada botón y enlace. La vista previa del lienzo y el archivo real son dimensiones diferentes — confía solo en el archivo real.
Viñeta 2: 🥊 RONDA DE FEEDBACK 1 — "La Galería de Villanos" (20 min)
Sistema: 🧑‍🤝‍🧑 [Humanos reales en el salón] — no requiere habilidades de computadora, solo valor.

El feedback real le gana a los aplausos imaginados. Elige al menos dos:

🎭 El Intercambio de Villanos: Intercambia laptops con un vecino (tu página exportada abierta en su navegador). Cada persona elige una carta de villano y revisa EN PERSONAJE, escribiendo exactamente 3 quejas en notas adhesivas:
Dr. Inversionista Escéptico — "¿Dónde está el dinero? ¿Por qué financiaría esto?"
La Abuelita Confundida — "Mijito, ¿qué vende esta página?"
Capitán Impaciente — revisa SOLO en un teléfono, se rinde después de 10 segundos de confusión.
⏱️ La Prueba de los 5 Segundos: Muestra tu página a alguien por 5 segundos, cierra la laptop, pregunta: "¿Qué hace este producto y en qué deberías hacer clic?" Si no pueden responder, tu sección Hero falló su historia de origen.
🤖 El Némesis IA: Sistema: 🌐 [Navegador: claude.ai] — de vuelta en el chat de tu Proyecto:

"Eres mi crítico de diseño más duro. Lista los 3 puntos más débiles de esta página para convertir visitantes, ordenados por daño."

Luego corrige SOLO los 3 problemas principales de vuelta en 🌐 Claude Design, y re-exporta el Standalone HTML (sí, una descarga nueva — el archivo nuevo reemplaza al viejo como tu fuente de verdad). Los héroes no pelean contra todos los villanos a la vez; así es como las películas terminan con malas secuelas.
Viñeta 3: El Cinturón de Herramientas — tu repositorio de Sistema de Marca en GitHub
Práctica de negocio: la marca es una dependencia reutilizable; cada sitio es un producto de ella. Un cinturón, muchas misiones. Esta sección tiene 5 pasos numerados: generar los archivos de marca, crear el repo en GitHub, autenticarte, y hacer push.



Paso 1 — Genera los archivos de tu sistema de marca localmente (en tu computadora)

Sistema: 🤖 [Sesión de Claude Code] — dentro de tu carpeta hackathon-hq. En la terminal: cd hackathon-hq luego claude si no estás ya en una sesión.

Ahora dile a Claude que cree la carpeta y archivos del sistema de marca. Pega este prompt exactamente (le dice a Claude todo lo que debe hacer, pero primero te muestra el plan):

"Necesito crear una carpeta de sistema de marca con design tokens reutilizables. Muéstrame el plan primero — no crees nada todavía. El plan debe incluir: (1) Crear una carpeta llamada brand-system al mismo nivel que hackathon-hq (un nivel arriba); (2) Adentro, crear tokens.css con variables CSS para: Azul Marino (#0A2342), Verde Neón (#39FF14), familias de fuentes (sans-serif como Arial o -apple-system), tamaños de fuente (base, encabezado, pequeño), escala de espaciado (8px, 16px, 24px, 32px), y radio de bordes. Haz que cada valor sea una variable CSS como --color-navy, --font-size-base, etc.; (3) Crear una carpeta components/ con dos archivos: button.html (un botón que usa SOLO nuestros tokens de marca vía variables CSS) y card.html (un componente de tarjeta usando solo tokens); (4) Crear README.md con: una tabla de paleta de colores hex (Azul Marino, Verde Neón, más acentos), reglas de fuentes, y lineamientos de voz/tono. Después de mostrar el plan, espera mi aprobación antes de crear cualquier cosa."

Claude muestra el plan. Léelo. Si se ve bien, dile:

"Plan aprobado, crea los archivos."

Claude pedirá permiso paso a paso ("¿Permitir a Claude crear la carpeta brand-system?" etc.). Aprueba uno a la vez, leyendo cada uno — cada permiso es un punto de control. No apruebes en bloque.

Qué verás al terminar:

Claude lista los archivos creados: brand-system/tokens.css, brand-system/components/button.html, brand-system/components/card.html, brand-system/README.md
✅ Verificación rápida: escribe /exit para salir de Claude Code, luego en la ⬛ Terminal normal:

ls -la ../brand-system

(Deberías ver la carpeta y los archivos. Si no hay nada, algo salió mal — pídele a Claude que lo rehaga.)



Paso 2 — Inicializa Git dentro de la carpeta brand-system

Sistema: 🤖 [Sesión de Claude Code] — todavía dentro de Claude Code:

"Navega a la carpeta brand-system, inicializa un repositorio Git, prepara (stage) todos los archivos, y haz commit con el mensaje 'Brand system v1'. Muéstrame el mensaje del commit, luego espera."

Qué verás:

Claude navega, crea el repo Git, prepara los archivos, hace commit. Te muestra una línea como [master (root-commit) abc1234] Brand system v1 4 files changed...
Eso es éxito. Tu sistema de marca ahora tiene control de versiones local.



Paso 3 — Crea el repo en GitHub (el hogar en línea de tu marca)

⚠️ Importante: Este paso sucede ANTES del push, para que GitHub esté listo para recibir.

Sistema: 🌐 [Navegador: GitHub]

Ve a github.com e inicia sesión (crea una cuenta gratis si es necesario — necesitarás el mismo login que usaste para gh auth login si aún no lo has hecho).
Busca el ícono + en la esquina superior derecha, haz clic → New repository.
Llena el formulario:
Repository name: brand-system (ortografía exacta, minúsculas, guion, sin espacios)
Visibility: Private (una marca comercial no gana nada con exposición pública)
⚠️ NO marques "Add a README" ni "Add .gitignore" — déjalos sin marcar. El repo debe estar completamente vacío, o el siguiente paso falla con un error confuso sobre "non-empty repository."
Haz clic en Create repository. Ahora estás en la página de tu repo nuevo (vacío).
Copia la URL de tu repo: verás un botón verde Code. Haz clic. Bajo "HTTPS", copia la URL (se ve como https://github.com/TU-USUARIO/brand-system.git). 📋 Pégala en un lugar seguro (un editor de texto, una nota) — la pegarás en Claude en el siguiente paso.

Momento de captura: la página del repo muestra "Quick setup" con tu URL HTTPS. Esa es la dirección donde tu código está a punto de vivir.



Paso 4a — Autenticación de GitHub por única vez (si no lo has hecho todavía)

⚠️ Sáltate esto si ya corriste gh auth login antes. Un login = listo para siempre para todos los repos.

Sistema: ⬛ [Terminal] (Terminal normal — si estás dentro de una sesión de Claude, /exit primero)

gh --version

❌ ¿command not found? Windows: corre winget install GitHub.cli, cierra y vuelve a abrir la terminal, luego corre gh auth login. Mac: corre brew install gh (o descarga de cli.github.com), luego corre gh auth login.

gh auth login

Te preguntará: GitHub.com → HTTPS → Login with a web browser → verás un código de dispositivo, abre tu navegador, pegas el código, apruebas. Listo.
🧠 Por qué: git push nunca acepta tu contraseña de GitHub — GitHub la retiró en 2021. Este login crea un token de autenticación moderno. Saltártelo = el colapso #1 de "¡¿por qué rechaza mi contraseña?!"



Paso 4b — Haz push de tu sistema de marca a GitHub

Sistema: 🤖 [Sesión de Claude Code] — de vuelta dentro de Claude Code (si saliste, cd hackathon-hq luego claude otra vez):

Dile a Claude que configure el remote y haga push. Reemplaza TU-USUARIO con tu nombre de usuario real de GitHub (el de la URL de tu perfil de GitHub):

"Dentro de la carpeta brand-system, configura el remote de Git a https://github.com/TU-USUARIO/brand-system.git, luego muéstrame lo que se va a subir (el diff/status), y espera mi aprobación."

Claude te muestra:

El remote ya está configurado
Una lista de archivos y commits a punto de subirse

Léela. Debería mostrar tus 4 archivos (tokens.css, button.html, card.html, README.md). Si se ve bien, dile a Claude:

"Aprobado, haz push ahora."

Claude hace push. Verás una salida como:

Enumerating objects: 8, done.
...
 * [new branch]      master -> master

✅ Verifica que el push funcionó: Sistema: 🌐 [Navegador: GitHub] — actualiza la página de tu repo brand-system. Ahora deberías ver:

El árbol de carpetas a la izquierda con la estructura de brand-system/
tokens.css, la carpeta components/, README.md todos visibles
Un mensaje de commit que dice "Brand system v1"
Si los tres están ahí, ¡ESTÁ VIVO! ⚡ Tu marca ahora vive en GitHub.

Momento de captura: la página del repo de GitHub ahora muestra tus archivos reales. Este es el "antes" y "después" del push — antes: página vacía, después: tu código.



Paso 5 — Etiqueta la versión (congélala en carbonita)

Sistema: 🤖 [Sesión de Claude Code] — dile a Claude:

"Crea un tag de Git llamado v1 y haz push del tag a GitHub. Avísame cuando esté listo."

Claude lo etiqueta y hace push del tag. Por qué importa: si alguna vez actualizas el sistema de marca después (v1.1, v2, etc.), siempre puedes recuperar la v1 exacta con este tag. Es una cápsula del tiempo.

✅ Verifica: Sistema: 🌐 [Navegador: GitHub] — en la página de tu repo, encuentra Tags (usualmente un enlace pequeño al lado derecho o bajo Releases). Deberías ver v1 en la lista.



Lo que acabas de construir:

Una carpeta en tu computadora (brand-system/) con cada ingrediente de diseño: colores, fuentes, componentes, voz.
Un historial de Git (cada cambio futuro queda registrado).
Un hogar en GitHub (privado, solo tú lo ves) — tu sistema de marca ahora es una dependencia reutilizable. Proyectos futuros pueden clonar v1 y heredar tus colores, fuentes, y estructura de componentes.
Un release etiquetado (v1) para que siempre puedas recuperar esta foto exacta.

Siguiente paso: cuando construyas la landing page, hereda de brand-system. Cuando construyas el siguiente producto, también hereda de brand-system. Una fuente de verdad, productos infinitos.

🔐 Recuadro — "Espera, ¿es seguro publicar mis colores?!" Sí. Los códigos hex no son secretos; IBM, Shopify y GOV.UK publican sistemas completos de tokens públicamente. Elegimos Private de todas formas porque una marca comercial no gana nada con exposición. Trata los logos — archivos reales con marca registrada — con más cuidado que una variable CSS. Tus tokens de marca deben ser aburridos, reutilizables y consistentes — no secretos.
Viñeta 4: Guarda el sitio en sí
Sistema: 🌐 [Navegador: GitHub] — crea un SEGUNDO repo vacío, misma receta que el Paso 3: nómbralo hackathon-landing, Private, sin README.

Sistema: 🤖 [Sesión de Claude Code] — pega (reemplaza TU-USUARIO, y dile a Claude el nombre real del archivo exportado si lo sabes):

"Mi página final exportada está en mi carpeta de Descargas (el archivo HTML más reciente ahí). Cópiala a esta carpeta renombrada a index.html — los servidores de hosting buscan exactamente ese nombre. Haz commit con el mensaje 'Soy un dios de la programación', configura el remote a https://github.com/TU-USUARIO/hackathon-landing.git, muéstrame el plan del push, y PAUSA hasta que te dé luz verde."

Misma rutina: aprueba paso a paso, di "Adelante," luego verifica en 🌐 GitHub que index.html aparece en el repo.


🤖 NÚMERO 4 — EL ATAQUE DE LOS CLONES: Agentes de IA + Ronda de Feedback 2
⚠️ SECCIÓN NUEVA: Configuración del sistema de agentes por primera vez

Si vas a usar el Equipo de Agentes de Diseño por primera vez, necesitas configurar los archivos de agentes primero. Es una configuración de una sola vez, pero es crítica.
Viñeta 0: Instala el Equipo de Agentes (configuración única)
Qué está pasando aquí: Estás instalando 23 archivos de agentes pre-construidos que orquestan un sistema de diseño multi-agente. Estos archivos viven en una carpeta oculta (.claude/) que Claude Code lee automáticamente.

Sistema: ⬛ [Terminal]

Primero, descarga u obtén la carpeta claude_setup/ que contiene todos los archivos de agentes. La carpeta debe tener esta estructura:

claude_setup/
├── agents/           (13 archivos de agentes)
├── commands/         (el playbook design-create.md)
└── (opcional: rules/, settings.json)

Si ya tienes los archivos descargados, navega a donde están:

cd /ruta/a/claude_setup
ls

Deberías ver las carpetas agents/ y commands/.

Ahora muévelas a la ubicación correcta (.claude/ dentro de tu proyecto):

[Para Windows PowerShell] — copia y pega LAS 4 líneas a la vez:

move agents ..\hackathon-hq\.claude\
move commands ..\hackathon-hq\.claude\
move rules ..\hackathon-hq\.claude\ 2>$null
move settings.json ..\hackathon-hq\.claude\ 2>$null

[Para Terminal de Mac/Linux] — copia y pega LAS 4 líneas a la vez:

mv agents ../hackathon-hq/.claude/
mv commands ../hackathon-hq/.claude/
mv rules ../hackathon-hq/.claude/ 2>/dev/null || true
mv settings.json ../hackathon-hq/.claude/ 2>/dev/null || true

✅ Verifica que el movimiento funcionó:

ls -la ../hackathon-hq/.claude/

Deberías ver las carpetas agents/ y commands/ (y quizás rules/, settings.json).

⚠️ Nota de la vida real (Windows): si mkdir -p te da error en PowerShell, es normal — la bandera -p es de Mac/Linux. En PowerShell usa solo mkdir .claude (y si dice que ya existe, ¡perfecto, continúa!).

Lo que acabas de hacer: Instalaste un sistema de orquestación multi-agente pre-construido en tu proyecto. Los agentes viven en .claude/ para que Claude Code los encuentre automáticamente.

🧠 Nota sobre /agents: En versiones recientes de Claude Code (v2.1.206+), el comando /agents fue eliminado. Ya no puedes listar los agentes con ese comando — pero no te preocupes: si los archivos están en .claude/agents/, Claude Code los lee. Para verificar, simplemente corre /design-create — si arranca el pipeline, todo está conectado.


Viñeta 0.5: ⚠️ CHECKLIST DE PRE-VUELO — Reúne Estas 8 Cosas Antes de Correr /design-create
Por qué importa: La calidad del pipeline de agentes depende completamente del input que des en C2 (el Brief de Diseño). Los estudiantes que se salten este checklist responderán las preguntas vagamente, obtendrán resultados genéricos, y culparán a la IA. Pero la IA es tan buena como el brief.

Esto toma 30 minutos máximo. Hazlo ahora, antes de escribir /design-create.



CHECKLIST — Copia esto en un archivo de texto y llénalo:

1. BÁSICOS DEL PRODUCTO

¿Nombre del producto (o nombre provisional)?
Una oración: ¿Qué hace?
Una oración: ¿Por qué existe / qué problema resuelve?

Ejemplo: "ED70 es una academia en línea que enseña a fundadores a construir productos web con IA. Resuelve el problema de que la mayoría de los fundadores no saben programar y aprender toma demasiado tiempo."



2. USUARIO OBJETIVO / PERSONA

¿Quién es tu usuario ideal? (¿rango de edad, trabajo, industria?)
¿Cuál es su dolor? (¿qué lo mantiene despierto en la noche?)
¿Qué tan técnico es? (¿no técnico? ¿desarrollador? ¿ambos?)
¿Qué dispositivo usa más? (¿móvil, escritorio, ambos?)

Ejemplo: "Fundadores de 25-40 años en Latinoamérica. Dolor: quieren lanzar rápido pero no saben programar. Suficientemente técnicos para usar herramientas web pero no son programadores. Escritorio primero, usan laptops para trabajar."



3. COMPETIDORES E INSPIRACIÓN

Nombra 2-3 competidores directos (si existen)
Encuentra 2-3 sitios web cuyo diseño admires (no tiene que ser un competidor — solo una vibra que te guste)
¿Qué te gusta de ellos? (¿limpio, audaz, minimalista, colorido, profesional?)
¿Qué quieres evitar? (¿saturado, anticuado, corporativo, etc?)

Ejemplo:

Competidores: Masterclass, Maven, Replit
Inspiración de diseño: Notion.so (limpio), Stripe.com (hero minimalista), ProductHunt (moderno)
Me gusta: heroes minimalistas, tipografía legible, mucho espacio en blanco
Evitar: demasiados colores, animaciones parpadeantes, muros densos de texto



4. PERSONALIDAD DE MARCA (si tienes una)

¿Cuál es la vibra de tu marca? (lista 3-5 adjetivos: enérgica, profesional, juguetona, audaz, minimalista, etc?)
¿Tienes colores de marca? (¿códigos hex? ¿o solo una sensación como "vibrante"?)
¿Tienes fuentes de marca? (¿o el sistema debería proponerlas?)
¿Cuál es tu tono de voz? (¿formal, conversacional, ingenioso, autoritativo, etc?)

Ejemplo:

Adjetivos: Enérgica, Profesional, Accesible, Moderna, Clara
Colores: Azul Marino (#0A2342) y Verde Neón (#39FF14) — cualquier otro está mal
Fuentes: Sans-serif limpia, nada decorativo
Voz: Conversacional pero autoritativa — somos expertos enseñándote



5. EL PRODUCTO / PÁGINAS

¿Cuáles son las páginas principales que el sitio necesita? (¿landing, nosotros, features, precios, blog, contacto, dashboard, etc?)
¿Cuál es el objetivo principal del sitio? (¿conseguir registros? ¿vender un curso? ¿mostrar trabajo?)
¿Features o secciones específicas? (¿testimonios, tabla de precios, FAQ, video demo, etc?)

Ejemplo:

Páginas: Landing (hero + features), Nosotros (equipo), Cursos (catálogo), Blog (recursos), Precios, Contacto
Objetivo principal: Que los fundadores se registren a un curso
Features: Testimonios de estudiantes, tabla comparativa, descarga de recurso gratis, formulario de captura de email



6. STACK TECNOLÓGICO (tu preferencia)

¿Te importa qué framework se usa? (¿Next.js, React, HTML/CSS, Vue, etc?)
¿Debería ser un sitio estático o una web app?
¿Preferencia de framework CSS? (¿Tailwind, shadcn, custom, etc?)

Ejemplo: HTML/CSS/JS plano para mantenerlo simple. Sin la complejidad de un framework.



7. REQUISITOS ESPECIALES

¿Necesitas modo oscuro?
¿Necesitas features de IA/LLM integradas? (¿chat, copiloto, etc?)
¿Necesitas soporte multi-idioma (i18n)? (¿solo inglés, o inglés + español, etc?)
¿Requisitos de accesibilidad? (el estándar WCAG 2.2 AA es bueno)

Ejemplo: Solo modo claro, sin modo oscuro. Sin features de IA por ahora. Soporte inglés + español. WCAG 2.2 AA.

🧠 ¿Qué significa esto? WCAG 2.2 AA = estándares de accesibilidad para personas con discapacidades (¿pueden usarlo lectores de pantalla? ¿personas con daltonismo pueden leerlo? ¿se puede navegar solo con teclado?). AA es el nivel estándar. i18n = "internacionalización" (palabra elegante para soporte multi-idioma).



8. TUS VICTORIAS / RESTRICCIONES

¿Qué es LO ÚNICO que DEBE quedar perfecto? (ej., "la sección Hero necesita convertir visitantes")
¿Qué es algo que NO te importa? (ej., "no necesita funcionar en IE11")
¿Presupuesto / tiempo? (no de dinero, sino la urgencia afecta decisiones)

Ejemplo:

Debe quedar perfecto: sección Hero que convierta fundadores en registros
No me importa: que funcione en navegadores viejos, app móvil
Tiempo: Necesito algo en 3 días



QUÉ HACER CON ESTE CHECKLIST:

Llénalo AHORA (30 minutos) — antes de correr /design-create
Guárdalo en un archivo de texto (ej., brief-proyecto.txt) en tu carpeta hackathon-hq
Cuando C2 (Brief de Diseño) haga preguntas, ya tienes las respuestas — sin titubeos, sin respuestas vagas
La calidad de tu resultado = calidad de tu input. Invierte tiempo aquí. Se paga en el resultado.

🧠 Pro tip: Si no sabes la respuesta a algo, está bien — el agente preguntará o propondrá algo. Pero saber aunque sea 5 de estas 8 cosas le gana a saber cero.



AHORA sí estás listo para el pipeline de agentes.
Viñeta 1: Entendiendo el Sistema de Agentes (antes de correrlo)
Concepto: Delegación de tareas. Claude Code puede despachar múltiples subagentes trabajando en paralelo — todo un escuadrón mientras tú, el CEO, haces cosas de CEO.

🧠 Reality Check de Fundador: Deja de mirar barras de progreso. Mientras tus clones programan, TÚ averigua cómo funciona el dinero. Sin modelo de ingresos = hobby con nombre de dominio.

Cómo funciona el sistema de agentes (el pipeline C1–C6):

El comando /design-create corre un pipeline estructurado de 6 fases que orquesta a tres agentes especialistas:

Fase
Qué Sucede
Qué Haces Tú
C1 — Escaneo Silencioso
El sistema detecta la configuración de tu proyecto (archivos, estilos, marca)
Nada — él lee
C2 — Brief de Diseño
El orquestador te hace 5-6 preguntas sobre el proyecto
Responde a fondo (esto es el 70% de la calidad)
C3 — Propuesta de Dirección
El orquestador propone 3 direcciones de diseño basadas en tu brief
Aprueba una dirección
C4 — Diseño en Paralelo
Tres agentes especialistas (UX, UI, Marca) trabajan simultáneamente con briefs HANDOFF
Espera — trabajo en segundo plano
C4.5 — Crítica
La compuerta de calidad revisa los tres para detectar mediocridad e incoherencias
Nada — sucede antes de que veas el resultado
C5 — Síntesis
Las especificaciones de los tres especialistas se fusionan en un documento
Lee design-specification.md
C6 — Assets (opcional)
Genera imágenes PNG reales según el manifiesto
Compuerta Sí/No — tú decides


La magia: C4 corre tres agentes en paralelo. Mientras un Claude solo tardaría 3 veces más, el equipo termina más rápido.


Viñeta 2: Corre el pipeline de agentes
Sistema: 🤖 [Sesión de Claude Code] — dentro de tu carpeta hackathon-hq, escribe claude si no estás en una sesión, luego:

/design-create

🧠 Pro tip de instructor: para una primera prueba, considera pedir el plan primero: "Muéstrame el plan completo de /design-create antes de hacer cualquier cosa." Ves todo el flujo, apruebas la estrategia, y gastas menos tokens.

Qué sucede después (espera estas pantallas):

Solicitud de permiso — Claude Code pide permiso para buscar tus archivos de agentes. Haz clic en Yes (opción 1).

C2 Brief de Diseño — Verás un cuestionario con preguntas de opción múltiple:

Tipo de proyecto (sitio de Marketing, SaaS, etc.)
Framework de frontend (Next.js, React, HTML Plano)
Sistema de diseño (Custom, shadcn, etc.)
Features (Modo oscuro, IA, etc.)
Inspiraciones visuales (puedes pegar URLs de sitios que admiras — ¡Claude los visitará y analizará!)
Requisitos especiales (accesibilidad, idiomas)

Responde cada una con honestidad. Estas respuestas son el "paquete de briefing" que reciben los especialistas. Input vago = output vago. Aquí es donde usas tu Checklist de Pre-Vuelo de la Viñeta 0.5.

Confirmación — Claude resume tus respuestas, te pide confirmar/enviar.

Nota sobre mood boards: si el sistema menciona que no puede generar "mood boards" o imágenes de referencia (porque falta un MCP de generación de imágenes como Gemini), elige "Proceed text-only" — el pipeline completo funciona con propuestas escritas detalladas. Las imágenes son un lujo, no un requisito.

C3 Propuesta de Dirección — Ves 3 direcciones de diseño propuestas, por ejemplo:

A: The Long Read (vibra Editorial/Revista)
B: Field Instrument (precisión Suiza/Industrial)
C: Vault Geometry (autoridad Art Deco/Brutalista)

Elige una. Esta es la primera compuerta de aprobación — la dirección guía todo lo que viene después.

C4 Diseño en Paralelo (la magia) — Verás una salida como:

( ) ux-designer     Design UX specifications...                 2m 3s ↓ 20.8k tokens
( ) ui-designer     Design UI specifications...                 1m 47s ↓ 22.1k tokens
( ) brand-designer  Design brand specifications...              ⏳ corriendo

Tres agentes trabajando al mismo tiempo. Solo espera. "No está pasando nada" es exactamente cómo se ve el trabajo en paralelo. Cuando los tres tengan palomita, Claude pasa a C4.5.

C4.5 Crítica — El agente de compuerta de calidad revisa el trabajo de los tres especialistas. Tú no ves esto — sucede tras bambalinas. Si detecta problemas, solo el agente señalado rehace su sección.

C5 Síntesis — Un agente final fusiona los tres resultados en documentos construibles:

design-specification.md (el entregable que tú lees)
DESIGN_SYSTEM.md (especificaciones de componentes, tokens)
asset-manifest.json (lista de imágenes a generar)

C6 Assets (opcional) — Claude pregunta: "¿Generar archivos PNG reales?"

Di Sí si quieres vistas previas (cuesta tokens, toma tiempo)
Di No para una corrida más rápida (las especificaciones quedan completas de todas formas)

Espera que el pipeline completo tome 5-10 minutos la primera vez. Las corridas futuras son más rápidas una vez que te familiarizas.


Viñeta 3: 🥊 RONDA DE FEEDBACK 2 — "La Saga de la Prueba de Estrés" (25 min)
La Ronda 1 probó el mensaje. La Ronda 2 prueba la máquina. Elige al menos dos:

💣 Cacería de Bugs con Premio: Sistema: 🌐 [Navegador: claude.ai] — en un chat, pega tu HTML final y di "Conviértelo en un artifact." Cuando se renderice en el panel lateral, haz clic en Publish (arriba del panel del artifact) → copia el enlace público. Cualquiera con el enlace puede abrirlo — sin necesidad de cuenta. Sistema: 📱 [Tu teléfono] — envía el enlace a 5 humanos con UNA instrucción: "Intenten romperlo. La primera persona que haga que el formulario haga algo tonto gana un taco." 🌮 Cada bug encontrado ahora es un bug que tus usuarios reales nunca conocerán.
🌗 El Duelo del Modo Oscuro: Sistema: 🧑‍🤝‍🧑 [Humanos reales] — en parejas. Cada pareja prueba el toggle de modo oscuro del otro en un teléfono Y una laptop. Califícalo: funciona en todos lados = 🏆, funciona en algunos = 🥈, invoca horrores de color de otra dimensión = de vuelta al escuadrón.
📊 El Mapa de Calor de Pasillo: Sistema: 🧑‍🤝‍🧑 [Humanos reales] — pasa un teléfono (o impresión) por el salón. Cada quien marca dónde fue su ojo PRIMERO (punto verde) y el elemento más confuso (punto rojo). Dos grupos de puntos rojos = tu siguiente misión de agentes.
🗳️ El Combate A/B en Jaula: Sistema: 🌐 [Navegador: claude.ai] — pide a Claude generar UN titular alternativo, publica ambas versiones como dos enlaces de artifact separados, envía cada uno a diferentes amigos: "¿Te registrarías? Sí/No, una palabra por qué." Datos > opiniones, incluso con n=10.

Alimenta los resultados de vuelta al escuadrón: Sistema: 🤖 [Sesión de Claude Code] —

"Aquí está el feedback de usuarios reales: [pega las quejas]. Corre subagentes para corregir los 3 problemas principales en paralelo. Plan primero."


🎬 ESCENA POST-CRÉDITOS: Publícalo
Ya tienes tres niveles de lanzamiento:

Nivel de energía
Camino
Sistema
Qué significa
😴 "Déjenme dormir"
Archivos locales
💻 Tu computadora
Eres dueño del HTML. Listo.
😎 "Suficientemente bueno"
Artifact Publicado
🌐 claude.ai
El enlace público de la Ronda 2 ES un lanzamiento.
🦄 "Futuro unicornio"
GitHub → hosting real → tu dominio
🌐 + ⬛
git push se convierte en deploy. Pide a tu instructor la lección de deployment — es un episodio completo aparte.


Regla de oro en cualquier caso: si la página salió de Claude Design, sigue editándola AHÍ y re-exportando. Las ediciones a mano en index.html se sobrescriben con la siguiente exportación. Una fuente de verdad, siempre.


🆘 BOTÓN DE PÁNICO — Cuando las Cosas se Ven Rotas (Anunciaron Su Propia Solución)
Ves...
Significa...
Haz esto
command not found
El programa no está instalado, o la terminal no ha detectado una instalación nueva
Instálalo (ver Viñeta 2B) · cierra y vuelve a abrir la terminal después de cualquier instalación
Please run /login o 401 Invalid authentication
Tu login de Claude expiró
🤖 En la sesión, escribe /login y presiona Enter
git push rechaza tu contraseña
GitHub retiró las contraseñas
⬛ Corre gh auth login (Número 3, Viñeta 3, Paso 4a)
El push falla mencionando "README" o "fetch first"
Tu repo de GitHub no estaba vacío
Borra el repo en 🌐 GitHub, recréalo SIN marcar el README
Claude "no hace nada" por mucho tiempo
Los agentes en segundo plano están trabajando
Escribe /tasks para asomarte · paciencia, héroe
Tu archivo se guardó como CLAUDE.md.txt
El Bloc de notas agregó una extensión traicionera
Guarda otra vez con "Tipo: Todos los archivos", o renombra el archivo
El navegador muestra una versión VIEJA de tu página
Caché del navegador, no es una falla real
Actualización forzada: Ctrl + Shift + R (Windows) / Cmd + Shift + R (Mac)
Estás perdido sobre en qué universo estás
Le pasa a todos
Ventana negra + chat en español = 🤖 sesión · ventana negra + comandos exactos = ⬛ terminal · /exit siempre te regresa a ⬛
Las capturas subieron pero Claude no las ve en el chat
Las cargas a Knowledge tardan en procesarse, o no estás en el proyecto correcto
🌐 Espera 30 seg después de subir. Actualiza la página del proyecto. Asegúrate de chatear DENTRO del proyecto (no un chat nuevo)
Claude genera una página pero no se parece a mis capturas de inspiración
No mencionaste las capturas en tu prompt
Regresa al Golpe 2 y agrega: "Mira mis capturas de inspiración para la dirección de estilo" — Claude necesita permiso explícito para usarlas
Mis capturas subieron pero el panel de Knowledge está vacío
Caché del navegador o la carga no terminó
🌐 Actualiza la página (F5) · si sigue vacío, intenta subir de nuevo con imágenes más pequeñas (< 5 MB cada una)
/design-create dice "command not found"
Los archivos de agentes no están en .claude/ o .claude/ no existe
Revisa: ¿tu carpeta hackathon-hq/.claude/ tiene agents/ y commands/? Si no, regresa al Número 4, Viñeta 0 (configuración de agentes)
/design-create corre pero los agentes nunca arrancan
Los archivos existen pero el frontmatter YAML está roto (descripción sin comillas, valores multilínea)
Abre un archivo de agente (ej., .claude/agents/ux-designer.md) y revisa el YAML. Pon comillas a todos los valores. Reinicia Claude Code después de corregir.
mkdir -p da error en Windows
La bandera -p es de Mac/Linux; PowerShell no la conoce
Usa solo mkdir .claude — y si dice "ya existe", perfecto, continúa
Permiso denegado al mover archivos (Windows)
Problema de sintaxis del comando move (PowerShell vs CMD)
Asegúrate de estar en PowerShell (no Símbolo del sistema). Usa diagonales invertidas \ en las rutas. Copia y pega las 4 líneas de move a la vez.
Los agentes están en .claude/ pero /design-create no los encuentra
.claude/ está en la ubicación incorrecta
.claude/ debe estar en la raíz de tu proyecto (al mismo nivel que .git/ y CLAUDE.md). No dentro de claude_setup/, no en la carpeta padre.
El comando /agents dice que fue eliminado
Versiones nuevas de Claude Code (v2.1.206+) quitaron ese comando
Es normal. Los agentes funcionan igual si están en .claude/agents/. Corre /design-create directamente para verificar.
El sistema pide "Gemini MCP" para mood boards
No tienes configurado un generador de imágenes
Elige "Proceed text-only" — el pipeline funciona completo sin imágenes


La habilidad universal: la mitad de los errores anuncian su propia solución en texto plano. Lee el mensaje antes de reaccionar a él.


🏆 EPÍLOGO
Validaste una idea, la construiste, versionaste un sistema de marca como una empresa real, sobreviviste dos rondas de feedback, y comandaste un escuadrón de agentes — sin escribir una sola línea de código tú mismo.

Aprendiste:

Cómo configurar un sistema multi-agente (carpeta .claude/, archivos de agentes)
Cómo correr un pipeline orquestado complejo (/design-create)
Las fases C1–C6 y dónde aprueban los humanos
Cómo tres especialistas trabajan en paralelo
Cómo las compuertas de calidad atrapan problemas antes de que los veas

Un gran prompt conlleva una gran responsabilidad.

Ahora ve por ese taco. Te lo ganaste. 🌮



ED70 Academy — Value Labs · Las Crónicas del Hackathon, Número 1 (Edición Completa con Orquestación de Agentes)


