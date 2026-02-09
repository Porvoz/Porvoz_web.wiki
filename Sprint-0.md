# Sprint 0
## Definición del Producto

### 1. Generalidades del Proyecto

#### Descripción del problema y solución

Muchas personas adultas y pacientes con enfermedades crónicas olvidan tomar sus medicamentos. En la mayoría de los casos no es por descuido, sino por la cantidad de medicamentos, los distintos horarios o simplemente por fallas de memoria. Estos olvidos pueden afectar seriamente la salud, generar complicaciones médicas y aumentar el riesgo de hospitalización.

Para los familiares o cuidadores esto representa una preocupación constante, ya que no siempre pueden estar presentes para recordar cada toma o confirmar que el medicamento fue consumido correctamente.

A partir de esta necesidad surge Porvoz, una aplicación web que apoya la toma de medicamentos mediante llamadas automatizadas con inteligencia artificial. El sistema permite que el cuidador configure los medicamentos, horarios y dosis, y que el paciente reciba una llamada por voz generada con IA que le indica exactamente qué medicamento debe tomar y en qué momento. Además, la aplicación registra si la llamada fue atendida o no, lo que permite al cuidador hacer seguimiento y tener mayor tranquilidad, incluso cuando no puede acompañar al paciente de forma presencial.

---

### Personas y roles del proyecto
Mateo Zacar y Styven Bedoya cumplen el rol de Product Owners, encargándose de definir las funcionalidades del producto y priorizar los requerimientos según las necesidades del usuario. Mariana participa como líder técnico, siendo responsable de la arquitectura del sistema y de las decisiones técnicas principales. El resto del equipo participa como programadores, apoyando el desarrollo del backend, frontend y la implementación general de la aplicación.

---

### Público objetivo y contexto
El público objetivo de Porvoz son personas que deben tomar medicamentos de forma regular, y en especial adultos que, por su rutina o por temas de memoria, pueden olvidar alguna dosis. La aplicación está pensada para apoyar a este tipo de usuarios mediante recordatorios claros y directos, sin procesos complejos ni configuraciones difíciles.
<p align="center">
  <img src="DiagramaContexto.png" alt="Diagrama de contexto Porvoz" width="600">
</p>



---

### Proceso de interacción

1. El cuidador registra al paciente y sus medicamentos.
2. Se configuran horarios y dosis.
3. El sistema realiza llamadas automáticas cuando corresponde la toma.
4. El sistema registra si la llamada fue atendida o no.
5. El cuidador consulta el historial de cumplimiento.
<p align="center">
  <img src="DiagramaFlujo.png" alt="Flujo de interaccion Porvoz" width="600">
</p>

---

### Glosario

**Adherencia al tratamiento:**  
Grado en el que una persona sigue correctamente las indicaciones médicas.

**Llamadas con IA:**  
Llamadas automáticas generadas por un sistema de voz artificial.

**Recordatorio de medicación:**  
Aviso por llamada que informa al usuario sobre la toma de un medicamento.

**Webapp:**  
Aplicación web interactiva que se ejecuta en un navegador y permite validar la idea del sistema y sus funcionalidades principales mediante una experiencia de uso dinámica.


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

Existen aplicaciones como Medisafe, MyTherapy y CareZone que ayudan a las personas a recordar sus medicamentos, pero todas dependen de notificaciones en el celular. Esto funciona solo si el paciente revisa el teléfono a tiempo, lo cual no siempre ocurre, especialmente en adultos que olvidan fácilmente sus dosis.

Porvoz es diferente y tan importante porque utiliza llamadas automáticas con inteligencia artificial para recordar los medicamentos directamente, sin depender de que el paciente vea el celular. Este enfoque garantiza que los recordatorios lleguen de manera activa y confiable, aumentando la adherencia al tratamiento y dando tranquilidad a los cuidadores. Ninguna de las otras aplicaciones ofrece este nivel de interacción directa y personalizada.

---
## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping
El Story Mapping del proyecto **Porvoz** se realizó utilizando la plataforma Trello, donde se organizaron las actividades principales del usuario, las épicas y las historias de usuario que componen la solución.

👉 Enlace al Story Mapping:  
https://trello.com/b/FVyaY6By/porvoz

---

### 3.2 Backlog del Producto
El Backlog del Producto contiene el conjunto priorizado de historias de usuario necesarias para desarrollar el MVP de la webapp Porvoz.

- El backlog está organizado en **épicas**.
- Se incluyen **al menos 20 historias de usuario**.
- Cada historia de usuario sigue el formato estándar:
  > *Como [tipo de usuario], quiero [objetivo], para [beneficio]*

👉 Enlace al Backlog del Producto (plataforma de gestión de proyectos):  
**[Agregar enlace aquí]**

---

### 3.3 Sprint 1 Planning
En esta sección se detallan las historias de usuario seleccionadas para el **Sprint 1**, de acuerdo con la prioridad definida por el Product Owner y la capacidad del equipo.

#### Historias de Usuario del Sprint 1
Para cada historia de usuario se debe especificar la siguiente información:

##### Historia de Usuario X
- **Descripción:**  
  Como __________, quiero __________, para __________.

- **Tareas:**
  - Tarea 1
  - Tarea 2
  - Tarea 3

- **Criterios de aceptación:**
  - Criterio 1
  - Criterio 2
  - Criterio 3

- **Estimación de esfuerzo:**  
  (Ejemplo: 3 puntos de historia / 5 horas)

- **Responsable:**  
  Nombre del integrante del equipo

(Repetir esta estructura para cada historia incluida en el Sprint 1)

---

## 4. Diseño de la Arquitectura

### 4.1 Alcance
El MVP de **Porvoz** tendrá como alcance principal el desarrollo de una **webapp funcional** que permita validar la solución propuesta frente al problema identificado.

El MVP incluirá:
- Funcionalidades esenciales para la gestión de usuarios.
- Configuración básica de recordatorios de medicamentos.
- Simulación o implementación inicial de llamadas automatizadas.
- Visualización del estado de cumplimiento del tratamiento.

Quedan fuera del alcance del MVP:
- Integraciones avanzadas con sistemas clínicos externos.
- Escalabilidad a nivel productivo o comercial.
- Certificaciones médicas o regulatorias.

---

### 4.2 Dimensiones del sistema y Requisitos No Funcionales

#### Dimensiones del sistema
- **Cantidad estimada de usuarios:**  
  (Ejemplo: hasta 100 usuarios concurrentes en el MVP)
- **Número de peticiones por segundo:**  
  (Ejemplo: bajo volumen, enfocado en uso académico)
- **Tiempos de respuesta esperados:**  
  (Ejemplo: menos de 2 segundos para operaciones principales)

#### Requisitos no funcionales
- **Seguridad:**  
  Autenticación básica, protección de datos sensibles.
- **Usabilidad:**  
  Interfaz sencilla, orientada a adultos mayores y cuidadores.
- **Accesibilidad:**  
  Tipografías legibles, contraste adecuado, lenguaje claro.
- **Disponibilidad:**  
  Acceso a través de navegador web.
- **Mantenibilidad:**  
  Código modular y documentado.

---

### 4.3 Modelado del Dominio

#### Entidades principales
A continuación se describen las principales entidades del dominio del negocio:

- **Usuario:** Persona que interactúa con la webapp.
- **Paciente:** Adulto mayor o paciente crónico que recibe recordatorios.
- **Cuidador:** Persona responsable del seguimiento del paciente.
- **Medicamento:** Información sobre dosis, horarios y frecuencia.
- **Recordatorio:** Evento programado para notificar la toma del medicamento.
- **Llamada:** Registro de llamadas automatizadas realizadas por el sistema.

#### Diagrama del dominio
En la siguiente figura se muestra el diagrama que representa las relaciones entre las entidades del dominio:

**[Insertar diagrama aquí]**

---

### 4.4 Descripción de los Componentes

El sistema Porvoz se compone de los siguientes componentes principales:

- **Frontend Web:**  
  Interfaz de usuario accesible desde navegador web.  
  Tecnologías: (Ejemplo: HTML, CSS, JavaScript, React)

- **Backend / API:**  
  Lógica de negocio y gestión de datos.  
  Tecnologías: (Ejemplo: Node.js, Express, Django, etc.)

- **Base de Datos:**  
  Almacenamiento de usuarios, pacientes, medicamentos y recordatorios.  
  Tecnologías: (Ejemplo: PostgreSQL, MySQL, MongoDB)

- **Servicio de Llamadas Automatizadas:**  
  Componente encargado de generar llamadas o simulaciones de recordatorio.  
  Tecnologías: (Ejemplo: API externa, IA, servicios de voz)

---

### 4.5 Diagrama de Componentes del Sistema

A continuación se presenta el diagrama de componentes que muestra la arquitectura general del sistema y la interacción entre sus módulos:

**[Insertar diagrama de componentes aquí]**

#### Justificación del diseño
El diseño arquitectónico propuesto responde a:
- La naturaleza de una **webapp orientada a prototipado**.
- La necesidad de **separación de responsabilidades**.
- La facilidad de mantenimiento y escalabilidad futura.
- El cumplimiento de los requisitos no funcionales prioritarios, especialmente usabilidad y accesibilidad.

---


---

## Prototipo

**Demostración del prototipo de la webapp Porvoz**  
- [Ver video del prototipo en YouTube](https://www.youtube.com/watch?v=DaOQr-f9_S8)
- [Ver pagina de presentación](https://www.porvoz.com/watch?v=DaOQr-f9_S8)

---

## Pruebas de reuniones con Product owners
<table align="center">
  <tr>
    <td align="center">
      <img src="prueba1.jpeg" width="300"><br>
      <em>Prueba 1</em>
    </td>
    <td align="center">
      <img src="Prueba2.png" width="300"><br>
      <em>Prueba 2</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Prueba3.png" width="300"><br>
      <em>Prueba 3</em>
    </td>
    <td align="center">
      <img src="Prueba4.png" width="300"><br>
      <em>Prueba 4</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Prueba5.png" width="300"><br>
      <em>Prueba 5</em>
    </td>
    <td align="center">
      <img src="prueba6.jpeg" width="300"><br>
      <em>Prueba 6</em>
    </td>
  </tr>
</table>
