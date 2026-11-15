# APEX

**Real Humanoid Combat League**

APEX es una plataforma web de un campeonato ficticio de combate entre robots humanoides, inspirada en la presentación de eventos deportivos profesionales como las artes marciales mixtas (MMA).

El proyecto busca ofrecer una experiencia visual moderna e interactiva en la que los usuarios puedan conocer a los atletas robóticos, consultar sus estadísticas, explorar eventos y descubrir los momentos destacados de los combates.

## Características

- **Eventos y boletería:** información de próximos combates y selector interactivo de entradas.
- **Atletas T800:** fichas técnicas con estadísticas y características de cada robot.
- **Telemetría:** ventanas modales con información detallada de los atletas.
- **Hall of Fame:** sección dedicada a los robots más destacados de la liga.
- **Highlights:** galería de repeticiones y momentos destacados.
- **Integración con API:** consulta de información de criptomonedas mediante CoinGecko.
- **Diseño responsive:** interfaz adaptable a dispositivos móviles, tablets y computadores.
- **Modo claro y oscuro:** diferentes apariencias visuales para la plataforma.

## Identidad visual

### Logo

![Logo de APEX](./img/logo.png)

El logotipo de APEX utiliza una composición tipográfica de alto impacto, con letras blancas sobre fondo oscuro y un punto rojo que refuerza la identidad de la marca.

### Paleta de colores

La identidad visual combina tonos oscuros, rojos intensos y grises neutros.

| Color | Código HEX | Aplicación |
|---|---|---|
| Onyx | `#0B090A` | Fondo principal |
| Carbon | `#161A1D` | Tarjetas y contenedores |
| Garnet | `#660708` | Superficies y detalles |
| Mahogany | `#A4161A` | Elementos secundarios |
| Red Dark | `#BA181B` | Acentos |
| Red | `#E5383B` | Botones y elementos destacados |
| Silver | `#B1A7A6` | Textos secundarios |
| Grey | `#D3D3D3` | Bordes y elementos neutros |
| Smoke | `#F5F3F4` | Textos y títulos |

[Ver paleta completa en Coolors](https://coolors.co/palette/0b090a-161a1d-660708-a4161a-ba181b-e5383b-b1a7a6-d3d3d3-f5f3f4-ffffff)

### Tipografía

APEX utiliza dos familias tipográficas:

- **Teko:** utilizada en títulos y elementos destacados.
- **Oswald:** utilizada en textos generales y componentes de la interfaz.

### Concepto visual

APEX combina la estética de las competiciones deportivas profesionales con elementos de ingeniería robótica.

Su diseño utiliza fondos oscuros, tipografía de alto impacto, imágenes de combate y componentes de interfaz inspirados en plataformas deportivas.

El modo claro ofrece una apariencia alternativa, conservando los colores y elementos representativos de la marca.

## Diseño de interfaz

### Wireframe

El wireframe presenta la estructura inicial y la distribución de las secciones principales de la plataforma.

[Ver wireframe de APEX](https://robot-rumble-wireframe.lovable.app)

### Mockup

El mockup representa la propuesta visual del sitio, incluyendo colores, tipografía, imágenes y componentes de interfaz.

[Ver mockup de APEX](https://t800-arena-showdown.lovable.app)

## Diseño asistido por IA y Prompt Engineering

Durante la etapa de diseño de APEX utilizamos **Lovable** para generar un prototipo visual mediante instrucciones estructuradas en lenguaje natural (*prompts*).

El objetivo fue definir la identidad visual, organizar las secciones principales y explorar funcionalidades interactivas antes de desarrollar manualmente nuestra plataforma con **HTML5, Tailwind CSS y JavaScript**.

El proceso se realizó mediante tres iteraciones.

### Prompt 1 — Creación de la landing page

**Fecha:** 5 de noviembre de 2026.

**Objetivo:** generar la primera versión de la plataforma, inicialmente denominada URKL.

**Prompt original:**

```text
Create a high-impact, minimalist sports landing page for a real humanoid robot MMA fighting league, inspired by URKL (Ultimate Robot Knock-out Legend) and the EngineAI T800 'White Eagle' combat robots. The primary goal of the landing page is event ticket sales and video highlights streaming.

1. TECH STACK & DESIGN SYSTEM:

- Framework: React, Tailwind CSS, Lucide Icons, UI components inspired by shadcn/ui.

- Aesthetics: Clean, high-tech sports journalism (like UFC or DAZN). NO sci-fi/arcade elements, no holograms, no neon lasers. Real-world robotics engineering (white matte shells, exposed metallic actuators, arena lights).

- Custom Color Palette (Tailwind Custom Config):

  * bg-main: #0B090A (Deep black arena background)

  * bg-card: #161A1D (Dark industrial panel gray)

  * red-primary: #E5383B (Bright action red for primary CTAs and LIVE tags)

  * red-accent: #BA181B / #A4161A (Active borders & secondary badges)

  * red-dark: #660708 (Subtle gradients on fight cards)

  * text-muted: #B1A7A6 / #D3D3D3 (Platinum gray for technical specs & subheadings)

  * text-light: #F5F3F4 / #FFFFFF (Pure white for main titles and robot panels)

- Typography: Use condensed bold sans-serif headers (like Teko/Impact style) and clean technical sans-serif for specs (Rajdhani/Inter style).

2. CORE PAGE SECTIONS:

- HEADER:

  * Floating, dark translucent navbar with backdrop-blur.

  * Left: League logo ("URKL" or "ROBO-COMBAT").

  * Center: Links for "Fight Card", "T800 Athletes", "Highlights", "Venues".

  * Right: Prominent "BUY TICKETS" button in #E5383B with hover effect.

- HERO SECTION (Ticket Sales Focused):

  * Background: Dark arena environment (#0B090A) with dramatic overhead stadium lighting.

  * Left Column: Bold header ("REAL HUMANOID COMBAT LEAGUE"), event countdown timer (Live event date & venue location), and an interactive "Quick Ticket Selector" widget inside a #161A1D container with zone choices (Ringside, VIP, General), pricing, and a primary CTA "Get Tickets Now" (#E5383B).

  * Right Column: High-resolution realistic photo of a white matte humanoid robot (EngineAI T800 style) in a striking MMA guard posture inside an octagon ring.

- MATCHUP CARD (Main Event):

  * A horizontal fight preview module comparing two T800 humanoid units (e.g., White Eagle vs. Steel Titan).

  * Show telemetry & stats (Weight in kg, Actuator Torque in Nm, Strike Velocity, KO Record) with minimalist progress bars.

- FIGHTERS GRID (T800 EngineAI Variants):

  * 3-card grid featuring fighter profiles. Cards styled in #161A1D with subtle #BA181B borders on hover.

  * Technical specs badge, weight class, and "View Telemetry" modal trigger.

- VIDEO HIGHLIGHTS / REPLAYS (DAZN Style Grid):

  * Video grid showcasing recent K.O. clips and fight teasers.

  * Dark cards with play button overlay in #E5383B, duration timestamps, and view counters.

- FOOTER:

  * Clean, dark footer with newsletter signup for fight alerts, sponsor logos, and social media links.
```

**Resultado de la primera iteración:**

Lovable generó la landing page inicial con navegación, presentación del evento, cuenta regresiva, comparación de luchadores, tarjetas interactivas y sección de highlights.

Algunas funcionalidades eran demostrativas y los datos de eventos y luchadores eran ficticios.

---

### Prompt 2 — Identidad APEX y nuevas páginas

**Fecha:** 5 de noviembre de 2026.

**Objetivo:** establecer la identidad APEX, reorganizar la página principal e incorporar nuevas páginas.

**Prompt original:**

```text
Update the current landing page project with the following changes, branding, routing, and new subpages:

1. BRANDING & HEADER UPDATES:

- Change the main brand logo to "APEX".

- Swap navigation menu items order to: 1. "Athletes" (T800 roster), 2. "Fight Card", 3. "Highlights", 4. "Events & Tickets".

- Add a subtle sponsor presenting line right above or next to the APEX logo: "Presented by Monster's Cinema".

- Keep the primary CTA button in #E5383B as "BUY TICKETS".

2. INDEX / HOME PAGE UPDATES:

- Reorder Sections: Position the T800 Athletes section BEFORE the Fight Card section on the main page.

- Presenting Sponsor Highlight: In the Hero Section, include a sleek badge reading "OFFICIAL HOST & PRESENTING SPONSOR: MONSTER'S CINEMA DRIVER-IN ARENA".

- Official Partners Grid: Right above the footer, add a minimalist, industrial-style Sponsors Section. Feature "Monster's Cinema" as the main headline/headline logo (Socio Titular), accompanied by a grid of fictive tech/hardware/sports brand logos in muted platinum/gray tones (#B1A7A6) that highlight on hover.

3. SUBPAGES & ROUTING (Set up internal React Router):

Create and connect the following 2 dedicated subpages from the main navigation:

- Athletes Subpage (/athletes):

  * Dedicated roster page for the T800 'White Eagle' and its variant combat models.

  * Interactive technical telemetry cards: Weight (kg), Joint Torque (Nm), Actuator Type, KO Record, and engineering blueprints.

- Events & Ticket Office Subpage (/events):

  * Full calendar list of upcoming APEX combat events.

  * Interactive venue selector (including special screenings at Monster's Drive-In Cinema).

  * Ticket tier options (Ringside, Drive-In VIP Box, General Admission) with direct checkout triggers.
```

**Resultado de la segunda iteración:**

Se reportó la incorporación de la identidad APEX, la reorganización de secciones y la creación de las páginas de atletas y eventos.

Lovable también reportó la corrección de un error relacionado con la actualización de la vista previa.

---

### Prompt 3 — Eventos y simulación de compra con criptomonedas

**Fecha:** 6 de noviembre de 2026.

**Objetivo:** mejorar la presentación de eventos e incorporar una experiencia interactiva de compra simulada.

**Prompt original:**

```text
Update the /events page with a high-impact, professional sports broadcast design (UFC/DAZN industrial aesthetic).

Arena Showcase Section:

Add a background hero card featuring an industrial MMA Octagon arena illuminated by intense top-down spotlights over a dark background (#0B090A).

Add venue details: "APEX Arena 01 - Monster's Cinema Drive-In Grounds", seating capacity, and interactive venue map toggle (Ringside, VIP, General Access).

Crypto Ticket Checkout Modal:

Under each ticket tier (e.g., Ringside $150 USD, VIP $100 USD), add a primary action button: "Pay with Crypto (Live CoinGecko FX)".

Integrate a dark-themed modal popup displaying real-time BTC/ETH price calculations, a mock wallet connection step (MetaMask / Phantom), a simulated QR payment deposit address, and a confirmation trigger generating a digital pass with a QR ticket.
```

**Resultado de la tercera iteración:**

Según el registro de Lovable, se implementaron:

- Una sección de arena de combate.
- Un selector de localidades.
- Categorías de entradas con precios ficticios.
- Consulta de cotizaciones de BTC y ETH mediante CoinGecko.
- Un flujo simulado de conexión de billetera.
- Generación de un pase digital con código QR.

También se reportó una prueba del flujo simulado de compra en la vista previa.

---

### Resultado del proceso de Prompt Engineering

El prototipo evolucionó mediante tres etapas:

1. **Generación:** creación de la landing page inicial y definición de la estética deportiva.
2. **Refinamiento:** incorporación de la identidad APEX y ampliación de las páginas.
3. **Funcionalidad:** exploración de una experiencia interactiva de compra simulada.

Este proceso permitió utilizar la inteligencia artificial como herramienta de apoyo durante el diseño, mediante instrucciones específicas, evaluación de resultados e iteraciones.

Posteriormente, utilizamos el mockup como referencia para desarrollar manualmente la plataforma APEX con HTML5, Tailwind CSS y JavaScript.

**Recursos del proceso:**

- [Ver wireframe de APEX](https://robot-rumble-wireframe.lovable.app)
- [Ver mockup de APEX](https://t800-arena-showdown.lovable.app)
- [Documentación de Prompt Engineering](https://github.com/Riwi-Coders/IA/blob/main/docs/prompt.md)
- [Proceso de desarrollo con IA](https://github.com/Riwi-Coders/IA/blob/main/docs/proceso.md)

**Nota:** APEX es un proyecto académico. Los eventos, patrocinadores, estadísticas y procesos de pago son demostrativos. El prototipo generado con IA y la implementación manual son proyectos diferentes.

## Tecnologías

- **HTML5:** estructura semántica de las páginas.
- **Tailwind CSS v4:** estilos personalizados y diseño responsive.
- **JavaScript:** interactividad y funcionalidades de la interfaz.
- **CoinGecko API:** consulta de información de criptomonedas.
- **Git y GitHub:** control de versiones y colaboración.
- **GitHub Pages:** despliegue de la plataforma web.

## Integración con API REST

APEX incorpora una integración con la API de CoinGecko para consultar información de criptomonedas.

La comunicación se realiza mediante JavaScript utilizando `fetch()`, que permite enviar solicitudes HTTP a los endpoints de la API y procesar las respuestas en formato JSON.

Esta integración permite trabajar con conceptos como:

- API REST.
- Solicitudes HTTP.
- Endpoints y URL.
- Método GET.
- Respuestas JSON.
- Programación asíncrona con `async/await`.

## Ejecución local

### Requisitos

- Visual Studio Code o cualquier editor de código.
- Un navegador web.
- Node.js y npm, si se desea recompilar Tailwind CSS.

### Pasos

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Riwi-Coders/apex-kombat.git
   ```

2. Acceder a la carpeta:

   ```bash
   cd apex-kombat
   ```

3. Instalar las dependencias:

   ```bash
   npm install
   ```

4. Ejecutar Tailwind CSS en modo desarrollo:

   ```bash
   npm run dev
   ```

5. Abrir `index.html` utilizando Live Server.

**Nota:** si el archivo CSS compilado ya está disponible, la página puede visualizarse sin ejecutar nuevamente la compilación de Tailwind CSS.

## Organización del proyecto

El desarrollo utiliza Git y GitHub para facilitar el trabajo colaborativo.

Las principales ramas son:

- `main`: versión principal del proyecto.
- `dev`: integración de funcionalidades y correcciones.
- `feature/index`: desarrollo de la página principal.
- `feature/events`: desarrollo de eventos y boletería.
- `feature/athletes`: desarrollo de atletas y estadísticas.

Las funcionalidades se integran mediante Pull Requests para mantener organizado el desarrollo.

## Estado del proyecto

**En desarrollo.**

APEX es un proyecto académico y demostrativo.

Las funcionalidades relacionadas con la compra de entradas y las reproducciones de video forman parte de una simulación y no representan transacciones ni transmisiones reales.

## Equipo

Proyecto desarrollado colaborativamente por la célula **Ex Machina**, durante el proceso de formación en desarrollo de software en RIWI.

**Integrantes:**

- Daniel Felipe Lombana Guevara.
- Samuel González López.
- Juan David Castañeda Gómez.
