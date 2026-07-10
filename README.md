# RQY1102 - Mirador 360° - Evaluación Final Transversal

## 1. Identificación del proyecto

**Asignatura:** RQY1102 Ingeniería de Software  
**Evaluación:** Evaluación Final Transversal - Semana 18  
**Equipo:** Grupo 2  
**Nombre del proyecto:** Mirador 360°  
**Tipo de solución:** Aplicación web responsive para administración de edificios y condominios.

## 2. Descripción del problema

El Edificio El Mirador presenta una administración principalmente manual de pagos, gastos comunes, morosidad, solicitudes de mantenimiento, comunicaciones y reportes. Esta situación genera errores de registro, atrasos en la gestión de pagos, baja trazabilidad, poca transparencia financiera y dificultades para que residentes, administración y comité puedan consultar información actualizada.

## 3. Propuesta de solución

Mirador 360° propone una plataforma web responsive que centraliza la gestión administrativa del edificio. La solución permite administrar residentes, departamentos, gastos comunes, pagos, morosidad, solicitudes de mantenimiento, notificaciones y reportes financieros. El sistema considera acceso por roles y una arquitectura modular basada en capas y patrón MVC.

## 4. Objetivo general

Desarrollar una solución tecnológica para el Edificio El Mirador que permita gestionar pagos, morosidad, solicitudes, reportes y notificaciones, mejorando la eficiencia administrativa, la transparencia financiera y la trazabilidad de las operaciones.

## 5. Objetivos específicos

- Registrar y mantener información de usuarios, residentes y unidades habitacionales.
- Gestionar pagos de gastos comunes, comprobantes y estado de morosidad.
- Automatizar notificaciones asociadas a pagos, deudas y solicitudes.
- Registrar y hacer seguimiento de solicitudes de mantenimiento.
- Generar reportes financieros y administrativos para la toma de decisiones.
- Validar la solución mediante requisitos, diagramas UML, prototipo, heurística y casos de prueba.

## 6. Integrantes y roles

> Completar con los nombres reales del equipo antes de entregar.

| Integrante | Rol | Responsabilidad |
|---|---|---|
| Integrante 1 | Jefe/a de proyecto | Planificación, coordinación, alcance, tiempo y costos. |
| Integrante 2 | Analista de requisitos | Levantamiento de RF/RNF y matriz de trazabilidad. |
| Integrante 3 | Arquitectura / desarrollo | Modelo 4+1, arquitectura MVC y decisiones técnicas. |
| Integrante 4 | Diseño UI/UX | Prototipo de alta fidelidad en Figma. |
| Integrante 5 | QA / Tester | Heurística de Nielsen, casos de prueba y evidencias. |

## 7. Módulos principales del sistema

- Usuarios y roles.
- Residentes y unidades habitacionales.
- Gastos comunes y pagos.
- Morosidad.
- Solicitudes de mantenimiento.
- Comunicaciones y notificaciones.
- Reportes financieros.
- Configuración del sistema.

## 8. Requisito principal defendido

El flujo principal del prototipo se centra en el **RF-07: Gestión de gastos comunes y pagos**, ya que permite demostrar el registro de pago, validación de datos, actualización del saldo del residente, generación de comprobante, control de morosidad y envío de notificación.

## 9. Arquitectura propuesta

El sistema utiliza una arquitectura en capas complementada con el patrón MVC:

- **Capa de presentación:** interfaz web responsive.
- **Capa de negocio:** lógica de pagos, morosidad, solicitudes, reportes y notificaciones.
- **Capa de datos:** repositorios y base de datos.
- **Capa de integración:** servicios externos de pago y notificaciones.

Además, se documenta el sistema mediante el modelo arquitectónico **4+1 UML**:

- Diagrama de casos de uso.
- Diagrama de clases.
- Diagrama de componentes.
- Diagrama de actividad.
- Diagrama de despliegue.

## 10. Prototipo de alta fidelidad

El prototipo fue desarrollado en **Figma** y contempla las siguientes pantallas principales:

- Inicio de sesión.
- Panel de control.
- Residentes.
- Registro de pago de gasto común.
- Confirmación de pago exitoso.
- Control de morosidad.
- Solicitudes de mantenimiento.
- Reportes financieros.

El enlace al prototipo debe agregarse en:

```text
05_Prototipo_AltaFidelidad/prototipo_enlace.txt
```

## 11. Estructura de entrega

```text
RQY1102_Mirador360_ET/
├── README.md
├── 01_Presentacion_Final.pptx
├── 02_Carta_Gantt.xlsx
├── 03_Planilla_Requisitos.xlsx
├── 04_Diagramas_4+1/
│   ├── Diagrama_Casos_Uso.pdf
│   ├── Diagrama_Clases.pdf
│   ├── Diagrama_Componentes.pdf
│   ├── Diagrama_Actividad.pdf
│   └── Diagrama_Despliegue.pdf
├── 05_Prototipo_AltaFidelidad/
│   ├── prototipo_enlace.txt
│   └── capturas/
│       ├── 01_login.png
│       ├── 02_dashboard.png
│       ├── 03_residentes.png
│       ├── 04_registrar_pago.png
│       ├── 05_pago_exitoso.png
│       ├── 06_morosidad.png
│       ├── 07_solicitudes.png
│       └── 08_reportes.png
├── 06_Heuristica_Nielsen.xlsx
├── 07_Registro_Casos_Prueba.xlsx
├── 08_Control_Versiones.xlsx
└── 09_DAS_Documento_Arquitectura.docx
```

## 12. Instrucciones para revisión

1. Abrir `01_Presentacion_Final.pptx` para revisar la presentación del proyecto.
2. Revisar `03_Planilla_Requisitos.xlsx` para consultar los requisitos funcionales y no funcionales.
3. Revisar la carpeta `04_Diagramas_4+1` para visualizar los diagramas UML.
4. Revisar `05_Prototipo_AltaFidelidad` para acceder al enlace de Figma y capturas del prototipo.
5. Revisar `07_Registro_Casos_Prueba.xlsx` y `06_Heuristica_Nielsen.xlsx` para validar la evaluación de calidad.
6. Revisar `09_DAS_Documento_Arquitectura.docx` para consultar la documentación técnica del sistema.

## 13. Control de versiones

El control de cambios del proyecto se encuentra en `08_Control_Versiones.xlsx`. En GitHub se recomienda usar commits descriptivos, por ejemplo:

- `Agrega planilla de requisitos v1.0`
- `Agrega diagramas UML 4+1`
- `Actualiza prototipo de pago RF-07`
- `Agrega casos de prueba y evidencias`
- `Entrega final Mirador 360`

## 14. Estado final

Entrega preparada para ser subida a AVA como archivo ZIP y replicada en GitHub con la misma estructura de carpetas.
