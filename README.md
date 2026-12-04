# Análisis de Datos

Repositorio diseñado para albergar los trabajos que tienen que ver con análisis de datos, tanto estadísticas como encuestas.

Cada proyecto vive en su propia carpeta, con sus datos, su documentación y los enlaces a las herramientas que se usaron.

## Proyectos

| # | Proyecto | Herramientas | Estado |
|---|----------|--------------|--------|
| 1 | [Riwi Asistencia](#proyecto-1--riwi-asistencia) | Google Sheets, Google Forms, Looker Studio | Completado |

---

## Proyecto 1 · Riwi Asistencia

Base de datos de asistencia para el curso de Análisis de Datos de Riwi, más un dashboard para interpretarla. El proyecto responde preguntas como: ¿qué porcentaje de coders asiste?, ¿qué tan puntuales son?, ¿qué clan o qué día tiene más ausencias? y ¿qué coders necesitan seguimiento?

> **Los datos son simulados.** Los nombres, las asistencias y las justificaciones son ficticios y se crearon solo con fines académicos.

### Contenido

- `Riwi_Asistencia_BD_.xlsx`: copia en Excel de la base de datos. Es una copia fija; la versión viva está en Google Sheets (ver enlaces).
- `docs/Riwi_Asistencia_looker.pdf`: exportación en PDF de las vistas y hallazgos del dashboard en Looker Studio.
- `docs/Registro_de_asistencia_formulario.pdf`: vista impresa del formulario de registro.
- `docs/Links de acceso.pdf`: respaldo de enlaces del proyecto.

### Enlaces

- **Base de datos en Google Sheets (solo lectura):** [Abrir Google Sheets](https://docs.google.com/spreadsheets/d/1WCT8R6s2_cnhSpYqBX3YNvu6BNOZy4l-fj82zFQ94ns/edit?usp=sharing)
- **Formulario «Registro de asistencia» (para responder):** [Abrir Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSdof7OWavPoldga5dCDd2PUGBOHKRUGQRIPIM7hNC-Cn_6n3w/viewform?usp=header)
- **Dashboard en Looker Studio:** [Ver Dashboard interactivo](https://datastudio.google.com/reporting/b6120959-bc3b-4dc3-bac6-0fd5ff848b7a)

### Resumen del dashboard (`26 oct 2026 - 20 nov 2026`)

- **% Asistencia general:** `48,61%` (con caída tras la segunda semana).
- **% Puntualidad:** `53,14%`.
- **Minutos tarde (promedio):** `23,38` min.
- **Ausencias totales:** `93`.
- **Por clan y día:** **Richie** presenta la menor asistencia (`42,5%`) y menor proporción de inasistencias justificadas (`42%` con excusa); el **viernes** registra la asistencia más baja (`45%`).
- **Seguimiento:** **20 de los 30 coders** (`66,67%`) acumulan 3 o más ausencias (con 16 casos concentrados en Richie y Ubuntu, destacando `C011` y `C020` con 6 ausencias cada uno).

### Estructura de la base de datos

| Hoja | Qué contiene |
|------|--------------|
| `Coders` | 30 coders ficticios (C001 a C030) con clan, cohorte, jornada, ruta y estado |
| `Clanes` | Los 3 clanes (Tesla, Richie y Ubuntu), su TL y su jornada |
| `Sesiones` | 12 sesiones (lunes, miércoles y viernes, del 26/10/2026 al 20/11/2026), con hora de inicio 6:00 a.m. |
| `Asistencias` | 360 registros, uno por coder y sesión. Es la tabla principal |
| `KPIs` | Indicadores calculados con fórmulas y una tabla dinámica por clan y día |
| `Catalogos` | Listas de valores permitidos (estados, jornadas, rutas) |
| `Documentacion` | Diccionario de datos: hoja, columna, tipo, descripción y ejemplo |
| `Respuestas de formulario` | Respuestas del Google Form vinculado |

### Tabla `Asistencias`

| Columna | Descripción |
|---------|-------------|
| `RegistroID` | Identificador único del registro |
| `Fecha` | Fecha de la sesión |
| `SesionID` | Sesión a la que corresponde (llave hacia `Sesiones`) |
| `CoderID` | Coder al que corresponde (llave hacia `Coders`) |
| `Estado` | `Presente`, `Tarde`, `Ausente` o `Excusa` |
| `HoraLlegada` | Hora en que llegó el coder (vacía si no asistió) |
| `MinutosTarde` | Minutos de retraso respecto a las 6:00 a.m. |
| `Justificacion` | Motivo, cuando el estado es `Tarde` o `Excusa` |
| `Clan` | Clan del coder |
| `DiaSemana` | Día de la semana de la sesión |
| `EsAsistencia` | 1 si el estado es `Presente` o `Tarde`; 0 en los demás casos |

### Indicadores

- **% asistencia:** registros con `EsAsistencia = 1` sobre el total de registros.
- **% puntualidad:** registros `Presente` sobre el total de asistencias.
- **Minutos promedio de retraso:** promedio de `MinutosTarde` en los registros `Tarde`.
- **% de inasistencias justificadas:** `Excusa` sobre el total de inasistencias (`Excusa` + `Ausente`).
- **Coders en alerta:** coders con 3 o más ausencias.

### Formulario de registro

El formulario «Registro de asistencia» recoge: marca temporal, `CoderID` (C001 a C030), sesión (S001 a S012), estado (`Presente`, `Tarde`, `Ausente`, `Excusa`), hora de llegada y justificación (para estados `Tarde` o `Excusa`). Está vinculado a la hoja de cálculo, de modo que cada envío se guarda como una fila en la pestaña de respuestas.

### Cómo reproducirlo

1. Abre el enlace de Google Sheets y haz una copia (**Archivo → Hacer una copia**), o importa `Riwi_Asistencia_BD_.xlsx` en tu Google Drive.
2. Conecta la pestaña `Asistencias` a Looker Studio (**Crear → Informe → Hojas de cálculo de Google**).
3. Crea los campos calculados y los gráficos descritos en la documentación del dashboard.

---

## Estructura del repositorio

```text
/
├── README.md
└── riwi-asistencia/
    ├── Riwi_Asistencia_BD_.xlsx
    └── docs/
        ├── Links de acceso.pdf
        ├── Registro_de_asistencia_formulario.pdf
        └── Riwi_Asistencia_looker.pdf
