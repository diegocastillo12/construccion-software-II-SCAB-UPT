# SCAB-UPT — Construcción de Software II

**Sistema de Control de Acceso Biométrico para Reducir la Suplantación de Identidad en los Procesos de Admisión de la Universidad Privada de Tacna, 2026**

| Dato | Detalle |
|---|---|
| Universidad | Universidad Privada de Tacna (UPT) |
| Curso | Construcción de Software II |
| Semestre | 2026-II |
| Docente | Mag. Ricardo Eduardo Valcárcel Alvarado |
| Proyecto | SCAB-UPT |

## Integrantes

| Integrante | Rol |
|---|---|
| Sergio Alberto Colque Ponce | Líder del equipo |
| Diego Fernando Castillo Mamani | Integrante |

## Descripción del proyecto

SCAB-UPT es un sistema de control de acceso biométrico orientado a los procesos de admisión de la UPT. Permite registrar y enrolar postulantes, gestionar sedes y aulas, verificar la identidad mediante huella dactilar con matching local a través del Agente SCAB, registrar los accesos y mostrar los resultados en tiempo real en una pantalla Kiosk, con el fin de reducir el riesgo de suplantación de identidad durante el examen de admisión.

**Flujo principal:** postulante → enrolamiento (mínimo 3 huellas) → habilitación → Agente SCAB → lector biométrico → matching local 1:N → validación → registro de acceso → Kiosk.

**Componentes:**

- **Panel web SCAB-UPT:** gestión de usuarios, postulantes, admisión, sedes, puertas, control de acceso, historial, alertas y auditoría.
- **SCAB Agent:** aplicación de escritorio para emparejar la puerta, capturar huellas y realizar el reconocimiento local con el lector biométrico.
- **Kiosk:** pantalla asociada a cada puerta/aula que muestra el resultado del acceso en tiempo real.

## Estado actual

| Aspecto | Estado |
|---|---|
| Desarrollo | Panel web, agente biométrico y Kiosk disponibles para validación |
| Catálogo de pruebas | 85 casos definidos (17 funcionalidades × 5 tipos de prueba) |
| Pruebas verificadas | 15 escenarios unitarios aprobados. Evidencias de inicio de sesión e Historial para el rol Postulante |
| Validaciones pendientes | Medición autorizada de CP-024, piloto con lector y revisión independiente del mantenimiento |
| Documentación | Formatos del proyecto y anexos publicados en la Unidad III |
| Implementación institucional | Pendiente |

## Organización del repositorio

```
construccion-software-II-SCAB-UPT/
├── README.md
├── UNIDAD_01/
│   ├── 01_Revision_de_Codigo/
│   ├── 02_Especificaciones_Funcionales/
│   ├── 03_Casos_de_Prueba/
│   ├── 04_Plan_de_Iteracion/
│   ├── 05_Laboratorios_y_Evidencias/
│   └── 06_Codigo_Fuente/
├── UNIDAD_02/
└── UNIDAD_03/
    ├── G02-Semana 01_ Evidencia de Pruebas de Software/
    ├── G02-Semana 02_ Lab. Mantenimiento de Software (Avance 50_)/
    ├── G02-Semana 03_ Plan de Mantenimiento (Finalizado 100_)/
    └── G02-Documentos del Proyecto/
        ├── 01_Formatos del Proyecto/
        ├── 02_Anexos del Proyecto/
        ├── 03_Codigo Fuente/
        └── 04_Video Funcionalidad/
```

### UNIDAD_01 — Revisión y planificación del software

| Carpeta | Contenido |
|---|---|
| `01_Revision_de_Codigo` | Laboratorio de revisión de código |
| `02_Especificaciones_Funcionales` | Laboratorio de especificaciones funcionales |
| `03_Casos_de_Prueba` | Casos de prueba y catálogo de pruebas |
| `04_Plan_de_Iteracion` | Planes de iteración |
| `05_Laboratorios_y_Evidencias` | Laboratorios desarrollados, informe ejecutivo, presentación y evidencias de ejecución |
| `06_Codigo_Fuente` | Código fuente del sistema |

### UNIDAD_02 — Desarrollo progresivo

Espacio reservado para los entregables, laboratorios y evidencias que se definan durante el desarrollo de la segunda unidad.

### UNIDAD_03 — Pruebas, mantenimiento y documentación final

| Entrega | Contenido |
|---|---|
| [Semana 01](UNIDAD_03/G02-Semana%2001_%20Evidencia%20de%20Pruebas%20de%20Software/) | Plan de casos de prueba y documentación de mantenimiento |
| [Semana 02](UNIDAD_03/G02-Semana%2002_%20Lab.%20Mantenimiento%20de%20Software%20%28Avance%2050_%29/) | Avance del Plan de Mantenimiento |
| [Semana 03](UNIDAD_03/G02-Semana%2003_%20Plan%20de%20Mantenimiento%20%28Finalizado%20100_%29/) | Plan de Mantenimiento final, Acta de Reunión 13 y diapositivas |

#### Documentos del proyecto

| Acceso | Contenido |
|---|---|
| [Formatos del proyecto](UNIDAD_03/G02-Documentos%20del%20Proyecto/01_Formatos%20del%20Proyecto/) | Factibilidad, visión, SRS, SAD, informe final y propuesta |
| [Anexos del proyecto](UNIDAD_03/G02-Documentos%20del%20Proyecto/02_Anexos%20del%20Proyecto/) | Diccionario de datos, documentación Scrum, estándar de programación, informe ejecutivo y entregas semanales |
| [Código fuente (ZIP)](UNIDAD_03/G02-Documentos%20del%20Proyecto/03_Codigo%20Fuente/scab-upt-main-publico.zip) | Copia pública del proyecto con la credencial privada de Supabase retirada |
| [Video de funcionalidad (RAR)](UNIDAD_03/G02-Documentos%20del%20Proyecto/04_Video%20Funcionalidad/G02-Semana%205.2%20Video%20funcional.rar) | Demostración del sistema para la Semana 5.2 |

## Flujo de trabajo

- Los avances que impliquen cambios en el código se registran mediante **commits**, **ramas** y **Pull Requests**.
- Cada laboratorio incluye su documentación y evidencias. Cuando hay código, se enlazan los archivos, commits o Pull Requests que permiten verificarlo.
- Las carpetas vacías contienen un archivo `.gitkeep` para que Git las registre; se pueden eliminar cuando la carpeta tenga contenido.
