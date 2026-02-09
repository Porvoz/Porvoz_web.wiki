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
