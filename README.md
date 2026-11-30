# 🧪 AsirTestLab — Simulacros de Examen

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Stack: JS/HTML/CSS](https://img.shields.io/badge/Stack-Pure%20JS%20%7C%20HTML%20%7C%20CSS-blue)](https://developer.mozilla.org/es/docs/Web/JavaScript)

**AsirTestLab** es una plataforma web de alto rendimiento diseñada para la realización de simulacros de examen tipo test. Cubre el ciclo de **ASIR (Administración de Sistemas Informáticos en Red)** y las oposiciones de **Osakidetza (Servicio Vasco de Salud)**, con una experiencia de aprendizaje interactiva, dinámica y visualmente atractiva.



---

## 🚀 Características Principales

### 🎯 Gestión de Asignaturas
Acceso a un catálogo organizado por categorías, con bancos de preguntas actualizados:

#### 🖥️ ASIR
Organizado por **Semestre 1**, **Semestre 2** y **Otros Semestres**:

**Semestre 1**
- **IPEI**, **BBDD**, **SSOO**, **LM**, **IAW**, **SRI**, **PUERTOS**

**Semestre 2**
- **ISSOO**: Implantación de SSOO (160 preguntas, UT1-UT8)
- **FH**: Fundamentos de Hardware (120 preguntas, UT1-UT6)
- **GBBDD**: Gestión de BBDD (119 preguntas, UT1-UT6)
- **PAR**: Planificación y Admin. de Redes (139 preguntas, UT1-UT7)
- **SAD**: Seguridad y Alta Disponibilidad (140 preguntas, UT1-UT7)

**Otros Semestres**
- **IPEII**: Itinerario Personal de Empleabilidad II (120 preguntas, UT1-UT6)
- **SSRS**: Seguridad en Sistemas, Redes y Servicios (140 preguntas, UT1-UT7)
- **ING**: Inglés Profesional (120 preguntas, UT1-UT6)

#### 🏥 Osakidetza
Oposiciones del Servicio Vasco de Salud:
- **COM**: Comun.
- **CELA**: Celador.
- **AUXENF**: Auxiliar de Enfermería.
- **AUXADM**: Auxiliar Administrativo.

### 🎮 Modos de Juego

#### 🔹 Modo Práctica (Normal)
Ideal para el estudio diario y repaso de conceptos.
- **Configuración flexible**: Elige entre presets (5, 10, 15, 20, 30, 50) o un número personalizado de preguntas.
- **Feedback inmediato**: Corrección en tiempo real con explicaciones detalladas.
- **Repaso de errores**: Al finalizar, accede a un desglose completo de las preguntas falladas para reforzar conocimientos.

#### 📚 Modo Estudio (Estudiar)
Diseñado para el aprendizaje profundo y sistemático de los conceptos sin la presión de cronómetros, puntuaciones ni penalizaciones.
- **Acceso completo**: Permite estudiar el banco de preguntas completo de la asignatura elegida.
- **Orden del banco**: Las preguntas se muestran siempre en el orden original del JSON, ideal para un repaso sistemático (especialmente útil en las asignaturas de Osakidetza).
- **Respuesta visible**: La opción correcta y su explicación se muestran automáticamente al cargar cada pregunta.
- **Navegación libre**:
  - Avanza y retrocede con los botones **Anterior** y **Siguiente**.
  - Salta directamente a cualquier pregunta con el **selector desplegable**.

#### ⚡ Modo Competitivo
Pon a prueba tus conocimientos bajo presión y compite con otros estudiantes.
- **Reto Estándar**: 30 preguntas aleatorias de la asignatura seleccionada.
- **Sistema de Penalización**: Se aplica una penalización de **-0.33 puntos** por cada respuesta incorrecta (fórmula: `aciertos - (errores / 3)`).
- **Cronómetro**: El tiempo es un factor determinante para el desempate.
- **Ranking Global**: Guarda tu puntuación y escala posiciones en el leaderboard guardado en **Google Sheets** (vía Google Apps Script).

### 🎨 Experiencia de Usuario (UI/UX)
- **Diseño Moderno**: Interfaz basada en *glassmorphism* con efectos visuales dinámicos y transiciones suaves.
- **Tematización Dinámica**: La interfaz adapta sus colores de acento según la asignatura seleccionada.
- **Responsive Design**: Totalmente optimizado para dispositivos móviles y escritorio.
- **Aleatorización inteligente**: Algoritmo de Fisher-Yates para barajar preguntas y, según la asignatura, también las opciones de respuesta:
  - **ASIR**: Preguntas y respuestas aleatorias en modo práctica y competitivo.
  - **Osakidetza** (Comun, Celador, Auxiliar de Enfermería, Auxiliar Administrativo): Preguntas aleatorias en práctica y competitivo, pero las opciones de respuesta mantienen el orden del JSON; en modo estudio, las preguntas siguen el orden del banco.

---

## 🛠️ Stack Tecnológico

La aplicación ha sido desarrollada priorizando la ligereza y el rendimiento, sin dependencias pesadas ni procesos de compilación complejos:

- **Frontend**: HTML5 Semántico, CSS3 Moderno (Variables, Flexbox, Grid) y Vanilla JavaScript (ES6+).
- **Backend**: Google Sheets + [Google Apps Script](https://developers.google.com/apps-script) para la persistencia del ranking global (código en `apps-script/Code.gs`).
- **Base de Datos**: Archivos JSON estructurados para los bancos de preguntas.
- **Despliegue**: Optimizado para Netlify.

---

## 📂 Estructura del Proyecto

```text
├── index.html              # Estructura principal y contenedores de pantallas
├── style.css               # Sistema de diseño, animaciones y responsive
├── app.js                  # Motor del test, gestión de estado e integración con el ranking (Google Sheets)
├── netlify.toml            # Configuración de despliegue
├── apps-script/Code.gs     # Backend del ranking (Google Apps Script)
└── data/
    └── preguntas/
        ├── asir/           # ASIR: sem. 1 (ipei, bbdd, …) y sem. 2 (impl-ssoo, hardware, …)
        └── osakidetza/     # Oposiciones (comun, celador, auxiliar-enfermeria, auxiliar-administrativo)
```

---

## 🔧 Instalación y Uso Local

Al ser una aplicación estática, no requiere instalación de dependencias.

1.  **Clona el repositorio**:
    ```bash
    git clone https://github.com/tu-usuario/TestApp.git
    ```
2.  **Abre el proyecto**:
    Simplemente abre `index.html` en tu navegador favorito.
    *Nota: Para que las peticiones `fetch` a los archivos JSON y al ranking funcionen correctamente, se recomienda usar un servidor local (ej: la extensión "Live Server" de VS Code).*

---

## 👤 Autor

Desarrollado con ❤️ por **Rubens Ballester** y **Mikel Rubio**.

---

*Este proyecto es de código abierto. Si encuentras algún error en las preguntas o quieres añadir nuevas funcionalidades, ¡las contribuciones son bienvenidas!*
