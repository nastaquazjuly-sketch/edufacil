# Documentación Técnica y Plan de Desarrollo por Sprints — EduFácil

**Proyecto:** EduFácil: Aplicación móvil educativa para el reforzamiento del aprendizaje estudiantil  
**Institución:** Instituto Superior Tecnológico Alberto Enriquez  
**Carrera / Área:** Desarrollo de software  
**Responsable:** Nastacuaz Taicuz Yuleixi  
**Fecha de propuesta:** 17/11/2026  
**Metodología:** Ágil Scrum (7 Sprints de 1 semana)  

---

## 1. Propósito y Alcance del Sistema

### 1.1 Problema que resuelve
Muchos estudiantes de educación básica, bachillerato e institutos tienen dificultades para comprender algunos temas explicados en clase o no disponen de tiempo suficiente para resolver dudas. **EduFácil** permite reforzar los contenidos desde cualquier lugar y al propio ritmo del estudiante mediante explicaciones sencillas, ejemplos prácticos, material de repaso y cuestionarios interactivos.

### 1.2 Objetivos del Proyecto
* **Objetivo general:** Desarrollar una aplicación móvil educativa que permita a los estudiantes reforzar los temas vistos en clases mediante explicaciones claras, ejemplos y actividades prácticas.
* **Objetivos específicos:**
  1. Proporcionar explicaciones sencillas sobre diferentes temas de estudio.
  2. Incorporar ejercicios y actividades para practicar los conocimientos adquiridos.
  3. Facilitar el acceso a materiales educativos desde dispositivos móviles.
  4. Ayudar a los estudiantes a identificar los temas que necesitan reforzar.

### 1.3 Funcionalidades Principales
1. Registro e inicio de sesión de los estudiantes.
2. Selección de materias y temas de estudio.
3. Explicaciones sencillas de los contenidos.
4. Ejemplos para facilitar la comprensión.
5. Ejercicios y cuestionarios interactivos.
6. Resultados de las actividades para conocer el progreso.
7. Material educativo para repasar las clases.

---

## 2. Stack Tecnológico y Estado Actual del Proyecto

El proyecto ya fue inicializado en `edufacil/` siguiendo las indicaciones de la *Guía de investigación y aprendizaje autónomo: App móvil multiplataforma con React Native y Expo*, incluyendo la ejecución de `npm run reset-project` (estructura activa en `src/app/` y respaldo en `example/`).

### 2.1 Versiones verificadas en el repositorio (`edufacil/package.json`)
| Componente | Versión / Configuración | Rol en EduFácil |
| :--- | :--- | :--- |
| **Expo SDK** | `~58.1.1` | Plataforma y herramientas base (Nueva Arquitectura habilitada). |
| **React Native** | `0.88.1` | Renderizado de componentes nativos en Android e iOS. |
| **React** | `19.3.0` | Gestión de componentes, props, hooks y estado. |
| **Expo Router** | `~58.0.34` | Navegación basada en archivos dentro de `src/app/`. |
| **TypeScript** | `~6.0.3` | Tipado estático (`strict: true`, alias `@/* -> ./src/*`). |
| **IDE / Pruebas** | Visual Studio Code + Expo Go | Desarrollo y validación en dispositivo físico. |
| **Compilación** | EAS Build (`eas-cli`) | Generación de APK instalable en la nube sin Android Studio. |

### 2.2 Dependencias adicionales por instalar (Guía §6 Paso 1)
Deben instalarse siempre mediante `npx expo install` para garantizar compatibilidad con Expo SDK 58:

```bash
npx expo install @react-native-async-storage/async-storage expo-haptics
```

### 2.3 Alineación entre la Propuesta (Node.js / Firebase) y la Guía (AsyncStorage)
* **Fase MVP (Sprints 1–5):** Siguiendo la arquitectura de la guía, la sesión del estudiante, fichas de repaso y resultados de cuestionarios se persisten localmente en JSON mediante `@react-native-async-storage/async-storage`. Esto permite probar en **Expo Go** y compilar en **EAS Build** sin fricción nativa ni dependencias de red obligatorias.
* **Fase de extensión (Sprint 6, opcional):** Toda la lógica de persistencia queda encapsulada en `src/lib/storage.ts`, lo que permite acoplar **Firebase** (Authentication / Firestore) o un backend **Node.js** sin reescribir las pantallas de la interfaz.

### 2.4 Configuración actual relevante (`app.json` y `tsconfig.json`)
* `app.json`: `scheme: "edufacil"`, `userInterfaceStyle: "automatic"` (habilita soporte de modo claro/oscuro con `useColorScheme`), `experiments.typedRoutes: true` y `experiments.reactCompiler: true`.
* `tsconfig.json`: extiende `expo/tsconfig.base` con `strict: true` y alias `@/*` apuntando a `./src/*`.

---

## 3. Arquitectura del Sistema (3 Capas)

Siguiendo el patrón de la guía, **las pantallas nunca acceden directamente al almacenamiento ni a los módulos del dispositivo**; consumen datos tipados desde `src/data/` y servicios desde `src/lib/`.

```mermaid
flowchart TD
    subgraph C1["Capa 1: Pantallas y Navegación · src/app/ (Expo Router)"]
        L["src/app/_layout.tsx (Stack raíz)"]
        AUTH["login.tsx / registro.tsx"]
        TABS["src/app/(tabs)/_layout.tsx"]
        M["index.tsx (Materias)"]
        R["repaso.tsx (Repaso)"]
        P["progreso.tsx (Progreso)"]
        TD["tema/[id].tsx (Explicación + Ejemplos)"]
        QZ["quiz/[temaId].tsx (Cuestionario)"]
    end

    subgraph C2["Capa 2: Datos y Lógica · src/data/ y src/lib/"]
        DM["src/data/materias.ts"]
        DT["src/data/temas.ts"]
        DQ["src/data/cuestionarios.ts"]
        LS["src/lib/storage.ts"]
        LF["src/lib/feedback.ts"]
    end

    subgraph C3["Capa 3: Módulos Expo y Dispositivo"]
        AS["@react-native-async-storage/async-storage"]
        HP["expo-haptics"]
        IC["@expo/vector-icons/Ionicons"]
    end

    L --> AUTH
    L --> TABS
    L --> TD
    L --> QZ
    TABS --> M
    TABS --> R
    TABS --> P

    M --> DM
    M --> LS
    TD --> DT
    TD --> LS
    R --> DT
    R --> LS
    QZ --> DQ
    QZ --> LS
    QZ --> LF
    P --> LS
    P --> DT

    LS --> AS
    LF --> HP
    TABS --> IC
```

### 3.1 Estructura de carpetas objetivo

```text
edufacil/
├── investigacion.md                # Respuestas de los 4 bloques (12 preguntas + fuentes)
├── DOCUMENTACION_TECNICA.md        # Este documento técnico y plan por Sprints
├── README.md                       # Guía de instalación, ejecución y bitácora de errores
├── app.json                        # Configuración de Expo y plugins
├── eas.json                        # Configuración de compilación APK en la nube
├── package.json
├── tsconfig.json
└── src/
    ├── app/
    │   ├── _layout.tsx             # Navegación raíz (Stack)
    │   ├── login.tsx               # Inicio de sesión
    │   ├── registro.tsx            # Registro de estudiante
    │   ├── (tabs)/
    │   │   ├── _layout.tsx         # Barra de pestañas inferior
    │   │   ├── index.tsx           # Pantalla Materias y Temas
    │   │   ├── repaso.tsx          # Pantalla Material de Repaso
    │   │   └── progreso.tsx        # Pantalla Progreso y Metas
    │   ├── tema/
    │   │   └── [id].tsx            # Detalle: explicación, ejemplos y resumen
    │   └── quiz/
    │       └── [temaId].tsx        # Cuestionario interactivo del tema
    ├── data/
    │   ├── materias.ts             # Catálogo de materias y niveles
    │   ├── temas.ts                # Explicaciones, ejemplos y fichas de repaso
    │   └── cuestionarios.ts        # Banco de preguntas por tema
    └── lib/
        ├── storage.ts              # Lectura/escritura JSON en AsyncStorage
        └── feedback.ts             # Respuesta háptica y utilidades de nivel
```

---

## 4. Diseño de Datos y Persistencia

### 4.1 Modelos de Datos (TypeScript)

```ts
// src/data/materias.ts
export type NivelEducativo = 'basica' | 'bachillerato' | 'instituto';

export type Materia = {
  id: string;
  nombre: string;
  descripcion: string;
  emoji: string;
  color: string;
  nivel: NivelEducativo;
};

// src/data/temas.ts
export type EjemploTema = {
  titulo: string;
  enunciado: string;
  solucionPasoAPaso: string[];
};

export type Tema = {
  id: string;
  materiaId: string;
  titulo: string;
  resumenCorto: string;
  explicacion: string[];
  ejemplos: EjemploTema[];
  puntosClave: string[];
};

// src/data/cuestionarios.ts
export type Pregunta = {
  id: string;
  temaId: string;
  enunciado: string;
  opciones: string[];
  indiceCorrecto: number;
  explicacionRespuesta: string;
};

// src/lib/storage.ts
export type Estudiante = {
  id: string;
  nombre: string;
  correo: string;
  nivel: NivelEducativo;
};

export type IntentoQuiz = {
  id: string;
  temaId: string;
  materiaId: string;
  aciertos: number;
  total: number;
  porcentaje: number;
  puntosGanados: number;
  fecha: string; // ISOString
};
```

### 4.2 Claves de Almacenamiento Local (`AsyncStorage`)
| Clave | Contenido (JSON) | Uso |
| :--- | :--- | :--- |
| `edufacil:usuario` | Objeto `Estudiante` | Mantener sesión activa y personalizar la pantalla de inicio. |
| `edufacil:repasados` | Arreglo `string[]` de `temaId` | Registrar temas marcados para repaso rápido. |
| `edufacil:historial` | Arreglo `IntentoQuiz[]` | Calcular puntos totales, nivel, meta semanal y temas por reforzar (`porcentaje < 70`). |

---

## 5. Plan de Desarrollo por Sprints (Scrum · 7 Semanas)

Cada Sprint tiene una duración fija de **1 semana** y cierra con verificación técnica en Expo Go.

### Sprint 1 (Semana 1): Investigación guiada, entorno y configuración
* **Fase del Formato:** Investigación y planificación (1 semana).
* **Base en la Guía:** Secciones 3 y 4.
* **Objetivos:** Completar la investigación teórica y dejar configuradas las dependencias del proyecto.
* **Tareas técnicas:**
  1. Redactar `investigacion.md` con las 12 preguntas de los Bloques A, B, C y D, citando fuentes oficiales (`docs.expo.dev`, `reactnative.dev`).
  2. Instalar `@react-native-async-storage/async-storage` y `expo-haptics` con `npx expo install`.
  3. Verificar salud del proyecto con `npx expo-doctor`.
* **Criterio de terminado (DoD):** `investigacion.md` completo y proyecto ejecutando sin errores en Expo Go.

### Sprint 2 (Semana 2): Diseño de interfaz y navegación por pestañas
* **Fase del Formato:** Diseño de la interfaz (1 semana).
* **Base en la Guía:** Sección 5 y Sección 6 (Paso 6).
* **Objetivos:** Definir el sistema visual y la navegación principal con Expo Router.
* **Tareas técnicas:**
  1. Configurar `src/app/_layout.tsx` (`Stack` raíz) y `src/app/(tabs)/_layout.tsx` (`Tabs` con iconos `Ionicons`).
  2. Crear pantallas base: `login.tsx`, `registro.tsx`, `(tabs)/index.tsx`, `(tabs)/repaso.tsx`, `(tabs)/progreso.tsx`.
  3. Estandarizar estilos (`StyleSheet`, Flexbox, espaciados, tarjetas y botones accesibles con `Pressable`).
* **Criterio de terminado (DoD):** Navegación completa entre pestañas y pantallas de acceso en dispositivo móvil.

### Sprint 3 (Semana 3): Acceso de estudiantes y catálogo de materias/temas
* **Fase del Formato:** Desarrollo de la aplicación (Semana 1 de 3).
* **Base en la Guía:** Sección 6 (Pasos 3 y 5).
* **Objetivos:** Implementar registro/inicio de sesión y exploración de materias y temas.
* **Tareas técnicas:**
  1. Desarrollar `src/lib/storage.ts` para sesión y lectura/escritura JSON.
  2. Implementar validación y persistencia en `login.tsx` y `registro.tsx`.
  3. Crear `src/data/materias.ts` y renderizar tarjetas filtrables por nivel/búsqueda con `FlatList` en `(tabs)/index.tsx`.
* **Criterio de terminado (DoD):** La sesión persiste al reiniciar la app y el estudiante puede filtrar y seleccionar materias.

### Sprint 4 (Semana 4): Explicaciones, ejemplos y material de repaso
* **Fase del Formato:** Desarrollo de la aplicación (Semana 2 de 3).
* **Base en la Guía:** Separación de datos y vistas (Paso 3).
* **Objetivos:** Presentar contenidos claros, ejemplos paso a paso y fichas de repaso.
* **Tareas técnicas:**
  1. Crear `src/data/temas.ts` con explicaciones breves, ejemplos resueltos y puntos clave.
  2. Desarrollar `src/app/tema/[id].tsx` con secciones de lectura, botón para marcar como repasado y enlace al cuestionario (`router.push`).
  3. Desarrollar `src/app/(tabs)/repaso.tsx` con acceso directo a fichas resumen y temas guardados para reforzar.
* **Criterio de terminado (DoD):** Todos los temas muestran explicación, ejemplos y sincronización con la pestaña Repaso.

### Sprint 5 (Semana 5): Cuestionarios interactivos, háptica y progreso
* **Fase del Formato:** Desarrollo de la aplicación (Semana 3 de 3).
* **Base en la Guía:** Sección 6 (Pasos 7 y 9: `useFocusEffect`, `Haptics`, cálculo de nivel).
* **Objetivos:** Evaluar el aprendizaje del estudiante e identificar temas que necesita reforzar.
* **Tareas técnicas:**
  1. Crear `src/data/cuestionarios.ts` y `src/lib/feedback.ts`.
  2. Implementar `src/app/quiz/[temaId].tsx` con control de estado (`useState`), retroalimentación inmediata por pregunta, vibración con `expo-haptics` y guardado de `IntentoQuiz`.
  3. Implementar `src/app/(tabs)/progreso.tsx` con `useFocusEffect` para recalcular puntos totales, nivel del estudiante, historial y listado automático de **temas por reforzar** (`porcentaje < 70`).
* **Criterio de terminado (DoD):** Cuestionario evaluado, feedback háptico activo y progreso persistido en `AsyncStorage`.

### Sprint 6 (Semana 6): Contenidos reales, retos de mejora y extensión opcional
* **Fase del Formato:** Incorporación de contenidos y ejercicios (1 semana).
* **Base en la Guía:** Sección 8 (Retos de mejora).
* **Objetivos:** Completar contenidos educativos y agregar mejoras de valor sobre la base de la guía.
* **Tareas técnicas:**
  1. Cargar contenidos completos (mínimo 4 materias con sus temas y cuestionarios verificados).
  2. Implementar retos de mejora de la guía:
     * **Estadísticas por materia y meta semanal:** barra de progreso hacia una meta semanal de puntos en `progreso.tsx`.
     * **Modo oscuro:** adaptación de colores usando `useColorScheme`.
  3. *(Opcional)* Integrar sincronización remota con Firebase o API Node.js en `src/lib/`.
* **Criterio de terminado (DoD):** Contenidos cargados, modo oscuro y estadísticas funcionando; `npx tsc --noEmit` y `npx expo lint` en cero errores.

### Sprint 7 (Semana 7): Pruebas integrales, compilación EAS (APK) y entrega
* **Fase del Formato:** Pruebas y correcciones (1 semana).
* **Base en la Guía:** Sección 6 (Paso 10), Sección 7 (EAS Build) y Sección 8 (Entregables y Rúbrica).
* **Objetivos:** Validar el sistema completo, compilar el APK y reunir la evidencia final.
* **Tareas técnicas:**
  1. Probar todos los flujos en celular con caché limpia (`npx expo start -c`).
  2. Configurar `eas.json` con perfil `preview` (`buildType: "apk"`) y generar el instalable con `npx eas-cli@latest build -p android --profile preview`.
  3. Documentar `README.md` y la **Bitácora de errores** (error, causa y solución).
  4. Capturar pantallas de todas las pestañas funcionando y grabar el video explicativo (máximo 3 minutos).
* **Criterio de terminado (DoD):** Repositorio GitHub completo con código, `investigacion.md`, `DOCUMENTACION_TECNICA.md`, `README.md`, bitácora, capturas, video y enlace de APK.

---

## 6. Comandos de Verificación y Compilación

| Propósito | Comando |
| :--- | :--- |
| Iniciar servidor de desarrollo (caché limpia) | `npx expo start -c` |
| Iniciar con túnel (redes distintas / laboratorio) | `npx expo start --tunnel` |
| Verificar tipos TypeScript | `npx tsc --noEmit` |
| Ejecutar linter de Expo | `npx expo lint` |
| Diagnosticar dependencias del SDK | `npx expo-doctor` |
| Configurar EAS Build | `npx eas-cli@latest build:configure` |
| Generar APK de prueba en la nube | `npx eas-cli@latest build -p android --profile preview` |

---

## 7. Plantilla de Bitácora de Errores (Evidencia de la Guía)

Registrar aquí cada incidente real encontrado durante los Sprints:

| Fecha | Sprint | Error observado | Causa raíz | Solución aplicada |
| :--- | :---: | :--- | :--- | :--- |
| *Ej. DD/MM* | *S1* | *"Project is incompatible with this version of Expo Go"* | *Versión de Expo Go desactualizada frente al SDK 58* | *Actualizar Expo Go en el teléfono o alinear paquetes con `npx expo install --fix`* |
| *DD/MM* | *S-* | | | |

---

## 8. Matriz de Evaluación contra la Rúbrica de la Guía (10 puntos)

* [ ] **Investigación (2 pts):** `investigacion.md` con las 12 respuestas propias y fuentes oficiales.
* [ ] **Funcionamiento (3 pts):** Todas las pantallas (acceso, materias, tema, repaso, quiz y progreso) funcionan sin errores en el celular.
* [ ] **Mejora propia (2 pts):** Meta semanal, estadísticas por materia y modo oscuro (`useColorScheme`) integrados.
* [ ] **Código y orden (1 pt):** Arquitectura en 3 capas (`src/app`, `src/data`, `src/lib`) y `README.md` completo.
* [ ] **Presentación (1 pt):** Video corto (máx. 3 min) explicando uso y decisiones técnicas.
* [ ] **Bitácora de errores (1 pt):** Errores documentados con causa y solución.
