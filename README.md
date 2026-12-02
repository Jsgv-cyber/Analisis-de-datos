# Análisis de Datos

Repositorio diseñado para albergar los trabajos que tienen que ver con análisis de datos, tanto estadísticas como encuestas.

Cada proyecto vive en su propia carpeta, con sus datos, su documentación y los enlaces a las herramientas que se usaron.

## Proyectos

| # | Proyecto | Herramientas | Estado |
|---|----------|--------------|--------|
| 1 | [Riwi Asistencia](#proyecto-1--riwi-asistencia) | Google Sheets, Google Forms, Looker Studio | En curso |

---

## Proyecto 1 · Riwi Asistencia

Base de datos de asistencia para el curso de Análisis de Datos de Riwi, más un dashboard para interpretarla. El proyecto responde preguntas como: ¿qué porcentaje de coders asiste?, ¿qué tan puntuales son?, ¿qué clan o qué día tiene más ausencias? y ¿qué coders necesitan seguimiento?

> **Los datos son simulados.** Los nombres, las asistencias y las justificaciones son ficticios y se crearon solo con fines académicos.

### Contenido

- `Riwi_Asistencia_BD_.xlsx`: copia en Excel de la base de datos. Es una copia fija; la versión viva está en Google Sheets (ver enlaces).

### Enlaces

- Base de datos en Google Sheets (solo lectura): `PEGAR_AQUÍ_EL_ENLACE`
- Formulario «Registro de asistencia» (para responder): `PEGAR_AQUÍ_EL_ENLACE_viewform`
- Dashboard en Looker Studio (próximamente): `PEGAR_AQUÍ_EL_ENLACE`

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
| `Justificacion` | Motivo, cuando el estado es `Excusa` |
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

El formulario «Registro de asistencia» recoge: marca temporal, `CoderID`, sesión, estado, hora de llegada y justificación. Está vinculado a la hoja de cálculo, de modo que cada envío se guarda como una fila en la pestaña de respuestas.

### Cómo reproducirlo

1. Abre el enlace de Google Sheets y haz una copia (Archivo → Hacer una copia), o importa `Riwi_Asistencia_BD_.xlsx` en tu Drive.
2. Conecta la pestaña `Asistencias` a Looker Studio (Crear → Informe → Hojas de cálculo de Google).
3. Crea los campos calculados y los gráficos descritos en la documentación del dashboard.

---

## Estructura del repositorio

```
/
├── README.md
└── riwi-asistencia/
    ├── Riwi_Asistencia_BD_.xlsx
    └── docs/            (capturas o PDF del formulario y del dashboard)
```

