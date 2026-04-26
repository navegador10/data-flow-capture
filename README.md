# data-flow-capture
Data-Flow Capture no es simplemente una aplicación móvil; es un motor de integridad de datos diseñado para empresas con operaciones críticas en campo. Esta solución elimina el 90% de los errores de transcripción, reduce el ciclo de reporte de días a segundos y garantiza la disponibilidad de información auditada e integrada para la toma de decision

# FormCapture - Sistema de Captura de Información

## 📌 Descripción del Proyecto

FormCapture es una aplicación orientada a la digitalización de información a partir de imágenes de formularios físicos. El sistema permite cargar imágenes, capturar datos manualmente, validarlos y almacenarlos para su posterior consulta.

---

## 🎯 Problema

Muchas organizaciones gestionan información en formularios físicos, lo que genera:

- Errores en la digitación
- Procesos lentos
- Dificultad en la trazabilidad de datos

---

## 💡 Solución

FormCapture permite:

- Cargar imágenes de formularios
- Visualizar y analizar la información
- Capturar datos manualmente
- Validar la información ingresada
- Almacenar y consultar registros

---

## 👤 Usuarios

- Digitadores
- Personal administrativo
- Empresas con procesos de captura de datos

---

## 🧾 Backlog del Producto

| ID | Historia de Usuario | Prioridad |
|----|--------------------|----------|
| HU1 | Cargar imágenes | Alta |
| HU2 | Visualizar imagen | Alta |
| HU3 | Capturar datos | Alta |
| HU4 | Validar datos | Alta |
| HU5 | Guardar información | Alta |
| HU6 | Consultar registros | Media |
| HU7 | Editar registros | Media |
| HU8 | Generar ID único | Media |
| HU9 | Buscar registros | Baja |
| HU10 | Exportar datos | Baja |

---

## 📌 Ejemplo de Historia de Usuario

**HU1 - Cargar imágenes**

Como digitador,  
quiero cargar imágenes de formularios,  
para iniciar la captura de datos.

**Criterios de aceptación:**

- Permite cargar archivos JPG y PDF
- Muestra vista previa de la imagen

---

## 📊 Tablero de Gestión

Se implementó un tablero Kanban en GitHub Projects con los siguientes estados:

- Pendiente
- En proceso
- Terminado

Cada historia de usuario se gestiona como un Issue, incluyendo:

- Responsable asignado
- Prioridad (labels)
- Criterios de aceptación
- Checklist de tareas

---

## 🔗 Ruta Crítica del Proyecto

### Actividades principales

| ID | Actividad | Dependencia |
|----|----------|------------|
| A1 | Análisis de requerimientos | - |
| A2 | Diseño de interfaz | A1 |
| A3 | Cargar imagen | A2 |
| A4 | Capturar datos | A3 |
| A5 | Validar datos | A4 |
| A6 | Guardar información | A5 |
| A7 | Pruebas | A6 |

### Secuencia crítica

A1 → A2 → A3 → A4 → A5 → A6 → A7

### Justificación

La secuencia se definió en función de las dependencias funcionales del sistema. Cada actividad requiere la finalización de la anterior para garantizar coherencia en el flujo de desarrollo y evitar retrabajos.

---

## 🔄 Integración del Proyecto

El proyecto integra tres elementos clave:

- **Backlog:** Define qué funcionalidades desarrollar
- **Tablero:** Permite visualizar el estado de cada tarea
- **Ruta crítica:** Define el orden lógico de ejecución

Esto garantiza trazabilidad completa del proyecto.

---

## 🧠 Decisiones Tomadas

### ✔ Priorización basada en MVP

Se priorizaron las funcionalidades núcleo (carga, captura, validación y almacenamiento) para asegurar valor desde las primeras iteraciones.

---

### ✔ Uso de metodología Kanban

Se seleccionó Kanban debido a la necesidad de flexibilidad y visualización continua del flujo de trabajo.

---

### ✔ Definición de criterios de aceptación

Se establecieron criterios claros en cada historia de usuario para facilitar la validación y pruebas del sistema.

---

## 🖥️ Flujo del Sistema

1. Cargar imagen
2. Visualizar información
3. Capturar datos
4. Validar información
5. Guardar datos
6. Consultar registros

---

## 🛠️ Tecnologías (puedes ajustar)

- Frontend: HTML, CSS, JavaScript
- Backend: (por definir)
- Base de datos: (por definir)
- Gestión: GitHub Projects

---

## 📈 Estado del Proyecto

- Funcionalidades núcleo: En desarrollo / Parcialmente completadas
- Funcionalidades adicionales: Pendientes

---

## 🎥 Video Pitch

(Agregar enlace aquí)

---

## 👥 Equipo

- Adelson Aguirre Rodríguez.
- Sergio Alonso Arboleda Sanchez.


---

## 📌 Conclusión

El proyecto FormCapture aplica prácticas de gestión ágil mediante el uso de backlog, tablero Kanban y ruta crítica, permitiendo una planificación estructurada y una ejecución eficiente del desarrollo.
