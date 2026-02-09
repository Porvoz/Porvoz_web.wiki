# Sprint 0 – Documento Maestro

## Proyecto Integrador 2

**Integrantes del equipo:**
- Luis Alfonso Agudelo Ramírez  
- Julián Lara Aristizabal  
- Matías Martínez Moreno  
- Nathalia Cardoza  
- Samuel Samper  

---

## Notas importantes

- Por cada sprint se debe contar con evidencias de las ceremonias realizadas (actas, grabaciones, fotos).
- Las entregas no se realizan en documentos Word, sino como secciones dentro de la Wiki.
- Cada sprint tiene sustentación obligatoria.
- La no asistencia de un integrante a la sustentación implica **0.0** en la nota del sprint.

---

## Entrega Sprint 0

### Entregables
- Repositorios creados
- Acuerdos con el cliente
- Evidencias de las ceremonias
- Definición del Producto
- Diseño de la Arquitectura
- Mockups de las Interfaces
- Sustentación (clientes y profesores)

### Ponderación

| Entregable | Peso |
|-----------|------|
| Repositorios, Wiki, acuerdos y evidencias | 10% |
| Definición del Producto | 20% |
| Diseño de la Arquitectura | 30% |
| Mockups de Interfaces | 20% |
| Presentación | 20% |

---

## Definición del Producto

### 1. Generalidades del Proyecto

#### Descripción del problema y solución

Muchas personas adultas y pacientes con enfermedades crónicas olvidan tomar sus medicamentos. Esto no siempre ocurre por descuido, sino por la complejidad de los tratamientos, la cantidad de medicamentos o fallas de memoria, lo que puede generar complicaciones graves de salud y hospitalizaciones evitables.

Porvoz surge como una solución basada en llamadas automatizadas con inteligencia artificial que recuerdan al paciente, mediante voz, qué medicamento debe tomar y en qué momento. El cuidador puede configurar medicamentos, horarios y dosis, y consultar el historial de llamadas atendidas o ignoradas, obteniendo mayor tranquilidad y control del tratamiento.

---

### Personas y roles del proyecto

- **Product Owners:** Mateo Zacar y Styven Bedoya  
- **Líder técnico:** Mariana  
- **Equipo de desarrollo:** responsables del frontend, backend y la integración general del sistema.

---

### Público objetivo y contexto

Porvoz está dirigido principalmente a adultos mayores y pacientes que deben seguir tratamientos médicos constantes. El sistema está diseñado para ser simple, accesible y evitar procesos complejos, priorizando recordatorios claros y directos mediante llamadas de voz.

---

### Proceso de interacción

1. El cuidador registra al paciente y sus medicamentos.
2. Se configuran horarios y dosis.
3. El sistema realiza llamadas automáticas cuando corresponde la toma.
4. El sistema registra si la llamada fue atendida o no.
5. El cuidador consulta el historial de cumplimiento.

---

### Glosario

**Adherencia al tratamiento:**  
Grado en el que una persona sigue correctamente las indicaciones médicas.

**Llamadas con IA:**  
Llamadas automáticas generadas por un sistema de voz artificial.

**Recordatorio de medicación:**  
Aviso por llamada que informa al usuario sobre la toma de un medicamento.

**Prototipo web:**  
Versión inicial del sistema para validar la idea y funcionalidades.

---

## Determinación de necesidades

### Requisitos funcionales
Los requisitos se obtendrán mediante técnicas de elicitación, documentando:
- Técnicas utilizadas
- Participantes
- Fecha de realización
- Evidencias del proceso

---

### Análisis de la competencia

Existen aplicaciones como Medisafe, MyTherapy y CareZone, basadas principalmente en notificaciones móviles. Estas dependen de que el usuario revise el teléfono, lo cual no siempre ocurre en adultos mayores.

Porvoz se diferencia al utilizar llamadas automáticas por voz, garantizando un recordatorio activo y directo, lo que mejora la adherencia al tratamiento y ofrece una ventaja competitiva clara.

---

## User Story Mapping y Backlog

### Story Mapping
[Tablero Trello](https://trello.com/b/FVyaY6By/porvoz)

### Backlog del Producto
El backlog se gestiona en la herramienta de gestión del proyecto e incluye al menos 20 historias de usuario agrupadas en épicas.

---

## Diseño de la Arquitectura

### Alcance del MVP
El MVP se centrará en la gestión de medicamentos, llamadas automáticas simuladas y consulta de historial.

### Requisitos no funcionales
- Usabilidad
- Accesibilidad
- Seguridad
- Rendimiento básico para un entorno web académico

### Modelado del dominio
Se definirán entidades como:
- Paciente
- Cuidador
- Medicamento
- Recordatorio
- Llamada

Se incluirán diagramas de clases o entidad-relación.

### Componentes del sistema
- Frontend web
- Backend de lógica de negocio
- Servicio de llamadas (simulado)
- Base de datos

### Diagrama de componentes
Se presentará un diagrama que justifique la arquitectura propuesta.

---

## Diseño de Interfaces

### Prototipo
Se presentará un prototipo interactivo (mockup).

### Pruebas de prototipo
Se realizarán pruebas iniciales de aceptación con usuarios.
