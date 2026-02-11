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
## Requisitos Funcionales del Sistema 

### Consideraciones de alcance
Los siguientes requisitos funcionales corresponden al desarrollo de un **Producto Mínimo Viable (MVP)** implementado como **webapp**, definido bajo restricciones de tiempo (un semestre académico), recursos económicos limitados y el objetivo principal de **validar la propuesta de valor del sistema antes de una posible evolución a aplicación móvil nativa**.

---

### RF-01. Registro de cuidadores
El sistema debe permitir que un cuidador se registre en la plataforma mediante un formulario con información básica (nombre, correo electrónico y contraseña).

---

### RF-02. Autenticación de cuidadores
El sistema debe permitir que los cuidadores registrados inicien sesión utilizando sus credenciales.

---

### RF-03. Cierre de sesión
El sistema debe permitir al cuidador cerrar sesión de forma segura.

---

### RF-04. Recuperación básica de acceso
El sistema debe permitir la recuperación de acceso mediante verificación por correo electrónico (flujo básico o simulado).

---

### RF-05. Creación de pacientes
El sistema debe permitir al cuidador registrar pacientes bajo su cuidado.

---

### RF-06. Edición de pacientes
El sistema debe permitir al cuidador modificar la información de un paciente registrado.

---

### RF-07. Eliminación de pacientes
El sistema debe permitir al cuidador eliminar pacientes, previa confirmación.

---

### RF-08. Asociación cuidador–paciente
El sistema debe permitir que un cuidador administre uno o varios pacientes.

---

### RF-09. Registro de medicamentos
El sistema debe permitir registrar medicamentos asociados a un paciente.

---

### RF-10. Edición de medicamentos
El sistema debe permitir modificar la información de un medicamento existente.

---

### RF-11. Eliminación de medicamentos
El sistema debe permitir eliminar medicamentos configurados.

---

### RF-12. Definición de dosis
El sistema debe permitir especificar la dosis de cada medicamento.

---

### RF-13. Definición de horarios
El sistema debe permitir definir uno o varios horarios para la toma de un medicamento.

---

### RF-14. Definición de frecuencia
El sistema debe permitir configurar la frecuencia de consumo (diaria, varias veces al día).

---

### RF-15. Programación automática de recordatorios
El sistema debe generar automáticamente recordatorios según la configuración del medicamento.

---

### RF-16. Gestión de agenda de recordatorios
El sistema debe mantener una agenda interna de recordatorios programados.

---

### RF-17. Ejecución de llamadas automatizadas
El sistema debe realizar llamadas automatizadas al paciente en el horario definido.

---

### RF-18. Mensaje de voz personalizado
El sistema debe generar un mensaje de voz indicando nombre del medicamento y dosis.

---

### RF-19. Registro del estado de la llamada
El sistema debe registrar si la llamada fue atendida o no atendida.

---

### RF-20. Registro de fecha y hora de llamadas
El sistema debe almacenar la fecha y hora de cada llamada realizada.

---

### RF-21. Historial de recordatorios
El sistema debe permitir al cuidador consultar el historial de recordatorios por paciente.

---

### RF-22. Filtros de historial
El sistema debe permitir filtrar el historial por fechas y paciente.

---

### RF-23. Panel principal del cuidador
El sistema debe mostrar un panel con información resumida del estado de los pacientes y recordatorios.

---

### RF-24. Visualización de próximos recordatorios
El sistema debe mostrar los próximos medicamentos a tomar.

---

### RF-25. Notificación visual en la webapp
El sistema debe mostrar alertas visuales sobre recordatorios próximos o fallidos.

---

### RF-26. Validación de datos de entrada
El sistema debe validar que los datos ingresados sean correctos antes de almacenarlos.

---

### RF-27. Manejo de errores funcionales
El sistema debe mostrar mensajes claros ante errores de operación.

---

### RF-28. Gestión básica de roles
El sistema debe manejar al menos el rol de cuidador como usuario principal.

---

### RF-29. Acceso desde navegador web
El sistema debe ser accesible desde navegadores web modernos sin instalación adicional.

---

### RF-30. Diseño responsive básico
El sistema debe adaptarse a diferentes tamaños de pantalla.

---

### RF-31. Persistencia de información
El sistema debe almacenar de forma persistente pacientes, medicamentos y recordatorios.

---

### RF-32. Asociación de llamadas a medicamentos
El sistema debe asociar cada llamada realizada con el medicamento correspondiente.

---

### RF-33. Visualización de estado del tratamiento
El sistema debe permitir visualizar si un paciente ha atendido o no sus recordatorios.

---

### RF-34. Configuración mínima del sistema
El sistema debe permitir configurar parámetros básicos del sistema (idioma, formato de hora).

---

### RF-35. Registro de actividad del sistema
El sistema debe registrar acciones relevantes realizadas por el cuidador.

---

### RF-36. Soporte para prototipo
El sistema debe permitir desactivar funcionalidades no críticas para demostraciones.

---

### RF-37. Acceso controlado a la información
El sistema debe asegurar que cada cuidador solo acceda a sus propios pacientes.

---

### RF-38. Visualización clara de información
El sistema debe presentar la información de forma clara y comprensible para el usuario.

---

### RF-39. Flujo completo de configuración
El sistema debe permitir completar el flujo desde registro hasta ejecución de llamadas.

---

### RF-40. Soporte para demostraciones académicas
El sistema debe permitir ejecutar escenarios de prueba para sustentaciones.

---

### Análisis de la competencia

Existen aplicaciones como Medisafe, MyTherapy y CareZone que ayudan a las personas a recordar sus medicamentos, pero todas dependen de notificaciones en el celular. Esto funciona solo si el paciente revisa el teléfono a tiempo, lo cual no siempre ocurre, especialmente en adultos que olvidan fácilmente sus dosis.

Porvoz es diferente y tan importante porque utiliza llamadas automáticas con inteligencia artificial para recordar los medicamentos directamente, sin depender de que el paciente vea el celular. Este enfoque garantiza que los recordatorios lleguen de manera activa y confiable, aumentando la adherencia al tratamiento y dando tranquilidad a los cuidadores. Ninguna de las otras aplicaciones ofrece este nivel de interacción directa y personalizada.

---
## 3. User Story Mapping y Backlog del Producto

El User Story Mapping y el Backlog del Producto del proyecto Porvoz se gestionan en un único tablero de Trello.

En este tablero se organizan las épicas en la columna To Do, cada una con su descripción y con etiquetas de prioridad basadas en la metodología MoSCoW (Must have, Should have, Could have, Won’t have).

[Enlace al tablero de Trello](https://trello.com/b/FVyaY6By/porvoz)

Las historias seleccionadas para el Sprint 1 son las siguientes (se toman de este tablero):

### HU-01 – Registrar medicamentos
Como familiar, quiero registrar medicamentos con horario y dosis para que el sistema envíe recordatorios automáticos.

**Tareas**
* Diseñar formulario simple de medicamentos
* Crear modelo de base de datos
* Validar horarios y duplicados
* Guardar medicamento asociado al paciente </br>

**Criterios de aceptación**
* Se puede registrar nombre, dosis y horario
* No permite horarios inválidos
* El medicamento queda activo para recordatorios

**Estimación de esfuerzo**
5 puntos

**Responsable**
Equipo Backend / Frontend
<br>
<br>

### HU-02 – Editar o pausar medicamentos
Como familiar, quiero editar o pausar un medicamento para adaptarme a cambios médicos.

**Tareas**
* Habilitar edición de medicamento
* Implementar opción de pausar/reactivar
* Actualizar estado en base de datos

**Criterios de aceptación**
* Se pueden modificar horarios y dosis
* Un medicamento pausado no genera recordatorios
* Los cambios se guardan correctamente

**Estimación de esfuerzo**

3 puntos

**Responsable**

Equipo Backend
<br>
<br>

### HU-04 – Llamadas automáticas con IA
Como paciente, quiero recibir llamadas automáticas en español para recordar tomar mi medicamento.

**Tareas**
* Integrar proveedor de llamadas (Twilio/Vonage)
* Configurar mensaje base en español
* Disparar llamada según horario

**Criterios de aceptación**
* El paciente recibe la llamada en el horario configurado
* El mensaje menciona el medicamento
* La llamada se registra en el sistema

**Estimación de esfuerzo**

8 puntos

**Responsable**

Equipo Backend / Integraciones
<br>
<br>

### HU-05 – Registrar confirmación de toma
Como sistema, quiero registrar si el paciente confirmó la toma del medicamento para medir la adherencia.

**Tareas**
* Capturar respuesta del paciente (sí/no)
* Guardar respuesta en base de datos
* Asociar respuesta a medicamento y horario

**Criterios de aceptación**
* La respuesta queda registrada correctamente
* Se diferencia entre confirmado y no confirmado
* La información es accesible para el dashboard

**Estimación de esfuerzo**

5 puntos

**Responsable**

Equipo Backend
<br>
<br>

### HU-09 – Detectar respuestas negativas
Como sistema, quiero identificar respuestas negativas o ausencia de respuesta para activar acciones automáticas.

**Tareas**
* Definir tipos de respuesta
* Implementar lógica de detección
* Registrar evento de alerta

**Criterios de aceptación**
* El sistema identifica correctamente respuestas negativas
* Se genera un evento de alerta
* El evento queda registrado

**Estimación de esfuerzo**

3 puntos

**Responsable**

Equipo Backend
<br>
<br>

### HU-11 – Dashboard básico de seguimiento
Como familiar, quiero ver un dashboard con el historial de tomas para monitorear la adherencia al tratamiento.

**Tareas**
* Diseñar vista básica del dashboard
* Consultar historial desde la base de datos
* Mostrar estado de cada medicamento

**Criterios de aceptación**
* Se visualiza el historial de tomas
* Se identifica claramente tomado / no tomado
* La información es clara y legible

**Estimación de esfuerzo**

5 puntos

**Responsable**

Equipo Frontend


---

## 4. Diseño de la Arquitectura

### 4.1 Alcance

El MVP de **Porvoz** va a tener como alcance el desarrollo de una webapp funcional que nos permitira validar la propuesta de valor principal de nuestro sistema: la generación de recordatorios de medicamentos mediante llamadas automatizadas simuladas y el registro del estado de cumplimiento.

En esta fase no se van a implementar la totalidad de los 40 requisitos funcionales definidos para el producto final. Nuestro MVP se va a centrar únicamente en el flujo esencial, para que nos permita demostrar que:

- Un cuidador puede configurar un medicamento.
- El sistema puede generar un recordatorio programado.
- Se puede simular la ejecución de una llamada.
- Se puede registrar si la llamada fue atendida o no.
- El cuidador puede visualizar el resultado.

El objetivo del MVP es validar técnicamente el flujo principal del sistema y demostrar que la solución propuesta responde al problema identificado, sin incluir funcionalidades secundarias o avanzadas.

Requisitos funcionales incluidos en el MVP:

- RF-01 Registro de cuidadores
- RF-02 Autenticación de cuidadores
- RF-03 Cierre de sesión
- RF-05 Creación de pacientes
- RF-08 Asociación cuidador–paciente
- RF-09 Registro de medicamentos
- RF-12 Definición de dosis
- RF-13 Definición de un horario básico (un horario diario)
- RF-15 Programación automática de recordatorios
- RF-17 Ejecución de llamadas automatizadas (simulada)
- RF-18 Mensaje de voz simulado
- RF-19 Registro del estado de la llamada
- RF-20 Registro de fecha y hora de llamadas
- RF-32 Asociación de llamadas a medicamentos
- RF-23 Panel principal del cuidador (versión básica)
- RF-33 Visualización de estado del tratamiento
- RF-26 Validación básica de datos
- RF-27 Manejo básico de errores
- RF-29 Acceso desde navegador web
- RF-31 Persistencia de información
- RF-37 Acceso controlado a la información

No incluiremos en el MVP:

- Recuperación de contraseña (RF-04)
- Edición y eliminación completa de pacientes (RF-06, RF-07)
- Edición y eliminación de medicamentos (RF-10, RF-11)
- Configuración avanzada de frecuencia (RF-14)
- Gestión avanzada de agenda (RF-16)
- Historial con filtros (RF-21, RF-22)
- Notificaciones visuales avanzadas (RF-25)
- Configuración de idioma o formato (RF-34)
- Registro detallado de actividad (RF-35)
- Soporte específico para demostraciones (RF-36, RF-40)
- Diseño completamente optimizado responsive (solo adaptación básica)
- Escenarios de múltiples pacientes complejos

---

### 4.2 Dimensiones del sistema y Requisitos No Funcionales

#### Dimensiones del sistema
Dado que nuestro MVP tiene como objetivo validar el flujo principal del sistema en un entorno un poco mas académico y con llamadas simuladas, las dimensiones previstas son limitadas y controladas.

Cantidad estimada de usuarios:

Se estima un máximo de 30 cuidadores registrados durante la fase MVP.
Concurrencia simultánea esperada: entre 5 y 10 usuarios activos al mismo tiempo.
El sistema no está diseñado en esta fase para soportar uso masivo ni despliegue comercial.

Número de peticiones por segundo:

Bajo volumen de tráfico, orientado a pruebas académicas.
Se estima entre 2 y 10 peticiones por segundo en escenarios normales de uso.
No se contemplan picos de alta demanda ni procesamiento en tiempo real de gran escala.

Tiempos de respuesta esperados:

- Inicio de sesión: menor a 2 segundos.
- Registro de paciente o medicamento: menor a 2 segundos.
- Carga del panel principal: máximo 3 segundos.
- Registro de estado de llamada simulada: inmediato tras la ejecución.

Requisitos no funcionales:

Seguridad

El MVP va a implementar un nivel básico de seguridad acorde a un entorno académico usando:

- Autenticación mediante correo y contraseña.
- Almacenamiento cifrado de contraseñas.
- Control de acceso para que cada cuidador solo pueda visualizar su propia información.
- Validación de sesiones activas.
- Protección básica contra acceso no autorizado.

No vamos a implementar mecanismos avanzados como autenticación multifactor ni vamos a utilizar auditorías de seguridad externas.

Usabilidad

Dado que el público objetivo incluye cuidadores y adultos mayores, la usabilidad es prioritaria para nosotros, incluso en el MVP:

- Interfaz sencilla y clara.
- Flujo lineal para registrar paciente y medicamento.
- Panel principal con información resumida.
- Mensajes explicativos en lenguaje no técnico.
- Reducción de pasos innecesarios en la configuración.

El sistema debe priorizar claridad sobre complejidad funcional.

Accesibilidad

El MVP contemplará criterios básicos de accesibilidad:

- Tipografías legibles.
- Tamaño de texto adecuado.
- Buen contraste entre fondo y texto.
- Diseño limpio y organizado.
- Compatibilidad con navegadores modernos.
- Adaptación básica a distintos tamaños de pantalla.

No se implementarán estándares avanzados de accesibilidad certificados en esta fase.

Disponibilidad

- El sistema será accesible desde navegador web sin necesidad de instalación.
- Funcionará en un entorno de despliegue académico o servidor de pruebas.
- No se garantiza alta disponibilidad empresarial.
- No se implementará infraestructura redundante en el MVP.

Mantenibilidad

El sistema será desarrollado siguiendo una estructura modular que facilite su evolución futura:

- Separación entre frontend, backend y base de datos.
- Código organizado por capas.
- Uso de control de versiones.
- Comentarios básicos en el código.
- Posibilidad de ampliar funcionalidades en versiones posteriores.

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

**<img src="https://github.com/user-attachments/assets/f052d337-5d6b-44d3-af70-cd23763c69e8"
     width="900">**

---

### 4.4 Descripción de los Componentes

El sistema **Porvoz** se compone de los siguientes componentes principales:

- **Frontend Web:**  
  Interfaz de usuario accesible desde navegador web, encargada de la interacción con el cuidador para la gestión de pacientes, medicamentos y recordatorios. 
 
  **Tecnologías:** HTML, CSS, Bootstrap y JavaScript.

- **Backend / API:**  
  Componente responsable de la lógica de negocio, autenticación de usuarios, gestión de pacientes, medicamentos, recordatorios y el registro de llamadas.
  
  **Tecnologías:** Django (framework backend en Python).

- **Base de Datos:**  
  Sistema de almacenamiento persistente que guarda la información de usuarios, pacientes, medicamentos, recordatorios y el historial de llamadas realizadas por el sistema. 
 
  **Tecnologías:** MySQL.

- **Servicio de Llamadas Automatizadas con IA:**  
  Componente encargado de generar llamadas automatizadas o simulaciones de recordatorios mediante mensajes de voz generados con inteligencia artificial. Para el MVP se utilizarán servicios de voz gratuitos o de prueba, priorizando soluciones open source o planes sin costo, con el fin de reducir gastos y validar la idea sin inversiones comerciales.  

  **Tecnologías:** Servicios de generación de voz con IA gratuitos.

---

### 4.5 Diagrama de Componentes del Sistema

A continuación se presenta el diagrama de componentes que muestra la arquitectura general del sistema y la interacción entre sus módulos:


<img src="https://github.com/user-attachments/assets/78f8f8a6-5eeb-4183-bbfd-3b01bb0b79ca"
     width="900">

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
- [Ver pagina de presentación](https://www.porvoz.com/)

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


Durante el desarrollo del **Sprint 0** se realizaron dos reuniones virtuales con los Product Owners del proyecto **Porvoz**, cada una con una duración aproximada de **30 minutos**. Estas reuniones tuvieron como objetivo alinear al equipo de desarrollo con la visión del producto, aclarar expectativas y definir el alcance inicial del proyecto para el semestre académico.

En la **primera reunión**, los Product Owners presentaron el contexto general del proyecto, explicando la problemática que se desea abordar y la idea principal de la solución. En este espacio se discutieron los **acuerdos iniciales**, las expectativas del cliente y el objetivo del producto a desarrollar durante el semestre. Asimismo, se aclaró que el enfoque sería un **MVP en forma de webapp**, orientado a la validación de la idea, sin compromisos comerciales ni implementación a nivel de producción.

La **segunda reunión** se centró en una **ronda de preguntas** por parte del equipo de desarrollo, orientadas principalmente al **Sprint 0**. Se resolvieron dudas relacionadas con el alcance funcional, las prioridades del producto y las funcionalidades mínimas esperadas. Esta sesión permitió concretar qué se desarrollará durante el semestre, delimitar responsabilidades y asegurar una comprensión común entre el cliente y el equipo sobre los entregables y objetivos del proyecto.
