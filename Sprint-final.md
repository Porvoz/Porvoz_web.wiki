# Caso de Negocio – Tercera Versión (Final)

**Porvoz: Sistema de Recordatorios de Medicamentos con Llamadas de Voz**

**Estado:** MVP Completado y Desplegado

---

# 1. Resumen Ejecutivo

Porvoz es una plataforma que llama por telefono a pacientes para recordarles sus medicamentos. La idea nace de un problema concreto: muchos adultos mayores olvidan sus tomas porque manejan varios horarios al dia, no recuerdan cual fue la ultima o no son cercanos a la tecnologia. Eso lleva a tratamientos a medias, recaidas y hospitalizaciones que se pudieron evitar.

El cuidador tampoco puede estar pendiente de cada toma. La llamada de Porvoz cubre ese hueco: se programa una vez con el medicamento, dosis y horario, y a partir de ahi el sistema llama solo. Si el paciente no contesta o dice que no tomo, el sistema reprograma y le avisa al cuidador. Para el paciente todo pasa por voz, no necesita abrir una app ni revisar el celular.

El MVP esta completo y desplegado: 142 tests pasando, 0 vulnerabilidades, corriendo en AWS, con panel de administracion, gestion de pagos y compliance legal incluido. Listo para clientes piloto.

---

# 2. Viabilidad del Proyecto

## 2.1 Descripción del Negocio

Porvoz es una plataforma que llama por teléfono a pacientes para recordarles sus medicamentos. El cuidador (familiar o personal de salud) registra al paciente, agrega los medicamentos con su dosis, horario e instrucciones, y a partir de ahí el sistema llama solo. Si el paciente confirma, se guarda. Si no contesta o dice que no tomó, el sistema reintenta y avisa al cuidador. Todo el historial queda disponible en la web.

**Misión:** Que los pacientes no olviden sus medicamentos y los cuidadores puedan saber, sin tener que estar presentes, si la toma se cumplió.

**Visión:** Ser la herramienta que cuidadores y centros de salud usan primero cuando necesitan asegurar la adherencia a un tratamiento.

---

## 2.2 Análisis del Mercado

Según la OMS (2003), cerca del 50% de los pacientes con enfermedades crónicas no toma su tratamiento como debería. En Colombia, según el DANE (2023), hay más de 5.7 millones de personas de 65 años o más, grupo donde se concentran los tratamientos con varios medicamentos al día. Las apps con notificaciones móviles requieren que el usuario abra la pantalla y reaccione; la llamada entra sola y se atiende por voz, sin abrir nada.

**Segmentos objetivo:** adultos mayores con tratamientos diarios, pacientes con enfermedades crónicas, familiares y cuidadores que no pueden estar presentes en cada toma, y centros geriátricos o clínicas ambulatorias.

---

## 2.3 Planes y Propuesta de Valor

| Plan | Descripción | Pacientes | Medicamentos | Llamadas/mes | Precio/mes (COP) |
|------|-------------|-----------|--------------|--------------|------------------|
| Gratuito | Prueba Porvoz sin costo | 1 | 2 | 15 | 0 |
| Basico | Un paciente bajo control total | 1 | 5 | 90 | 24.900 |
| Familiar | Cuida a toda la familia desde un solo lugar | 4 | Sin limite | 300 | 59.900 |
| Profesional | Para cuidadores independientes y equipos de salud | 10 | Sin limite | 900 | 139.900 |

**Propuesta de valor:** la llamada llega sola, sin que el paciente tenga que abrir una app. El cuidador no necesita estar pendiente de cada toma: el sistema le avisa solo cuando algo sale mal.

---

## 2.4 Finanzas

### Presupuesto Pre-Operacion

| Rubro | Subtotal (COP) |
|-------|----------------|
| Personal (4 personas x 1 mes a 1.462.000) | 5.848.000 |
| Twilio credito inicial (~$20 USD) | 84.000 |
| Google Gemini API credito inicial (~$10 USD) | 42.000 |
| GitHub Team (4 usuarios, 1 mes) | 67.000 |
| Registro de dominio .com (1 año) | 50.000 |
| Material digital basico | 100.000 |
| **TOTAL PRE-OPERACION** | **6.191.000** |

### Costos Fijos Mensuales de Operacion

| Rubro | Valor mensual (COP) |
|-------|---------------------|
| Servidor en la nube (AWS EC2) | 63.000 |
| Base de datos en la nube (RDS) | 63.000 |
| Almacenamiento de audios y registros | 8.400 |
| Dominio .com (prorrateado) | 4.200 |
| Numero de telefono Twilio | 5.000 |
| Gemini API (colchon) | 10.000 |
| GitHub Team | 84.000 |
| Correos transaccionales | 42.000 |
| **TOTAL COSTOS FIJOS** | **279.600** |

### Costos Variables y Margen por Plan

El costo por llamada se calcula con la tarifa de Twilio para moviles colombianos ($0.0377 USD/min ≈ 158 COP/min), duracion promedio de 20 segundos y colchon del 35% para reintentos: **75 COP por llamada**. El costo estimado por plan tambien considera consumo proporcional de Gemini API, almacenamiento y envio de correos.

| Plan | Llamadas/mes | Costo estimado (COP) | Precio (COP) | Margen por cliente |
|------|-------------|----------------------|--------------|-------------------|
| Gratuito | 15 | 1.200 | 0 | -1.200 |
| Basico | 90 | 7.200 | 24.900 | 17.700 |
| Familiar | 300 | 24.000 | 59.900 | 35.900 |
| Profesional | 900 | 72.000 | 139.900 | 67.900 |

### Punto de Equilibrio

Con costos fijos de 279.600 COP/mes:
- Solo Basico: 279.600 / 17.700 = **16 clientes**
- Solo Familiar: 279.600 / 35.900 = **8 clientes**
- Solo Profesional: 279.600 / 67.900 = **5 clientes**

**Escenario rentable de referencia:** 5 Basico + 3 Familiar + 1 Profesional = margen de 63.400 COP/mes positivo (sin contar clientes Gratuito, que funcionan como canal de adquisicion).

---

## 2.5 Riesgos

| Codigo | Riesgo | Probabilidad | Impacto | Mitigacion |
|--------|--------|-------------|---------|------------|
| R1 | Falla del servicio de llamadas (Twilio) | Poco Probable | Critico | Proveedor alternativo configurado; alertas si no hay respuesta en 5 min |
| R2 | Cambio de normativa telecomunicaciones | Posible | Critico | Revision periodica de regulaciones; consulta legal antes del lanzamiento |
| R3 | Pocos clientes al inicio | Muy Probable | Moderado | Prueba piloto con al menos dos centros geriatricos antes del mes 3 |
| R4 | Competencia con mas recursos | Posible | Moderado | Diferenciacion en facilidad de uso y clasificacion de respuestas con IA |
| R7 | Datos de pacientes expuestos | Raro | Catastrofico | Revision de permisos en cada sprint; cifrado de informacion de salud |
| R9 | Problemas legales con datos de salud | Raro | Critico | Revisar con abogado los permisos necesarios antes del lanzamiento |
| R10 | Sistema no aguanta muchos usuarios | Poco Probable | Critico | Pruebas de carga antes de lanzar; arquitectura preparada para escalar |

---

## 2.6 Analisis de Viabilidad

**El proyecto es viable tecnica y operativamente.**

### Viabilidad Tecnica

El stack completo esta implementado y corriendo en produccion: Django + PostgreSQL + Redis + Celery + Twilio + Google Gemini. La suite de 142 tests pasa con 0 vulnerabilidades criticas. El CI/CD con GitHub Actions valida cada cambio antes de que llegue a produccion. Los webhooks de Twilio funcionan con validacion de firma, el sistema clasifica respuestas por voz con IA, y Celery maneja reintentos automaticos sin intervencion humana. 

### Viabilidad Operativa

El sistema puede mantenerse con un equipo minimo de 3 personas (backend, devops, frontend/UX) con 2-4 horas semanales de monitoreo. La infraestructura en AWS EC2 (t3.medium) + RDS PostgreSQL + ElastiCache Redis soporta la carga actual y escala horizontalmente si el volumen crece: los workers de Celery se multiplican sin cambios en la arquitectura y RDS soporta failover automatico. Disponibilidad esperada del 99.5%.

### Viabilidad de Mercado

El problema existe y tiene escala: el 50% de pacientes cronicos no toma su tratamiento correctamente (OMS) y en Colombia hay 5.7 millones de personas mayores de 65 años (DANE 2023), la mayoria con tratamientos de varios medicamentos al dia. La solucion por voz es diferenciada: no requiere que el paciente tenga smartphone ni sepa usar apps.

**Validacion con usuarios:** hecha en las pruebas de usabilidad que salen en este documento

## 2.7 Conclusion de Viabilidad

El proyecto es viable y tecnicamente, el MVP esta completo, desplegado y probado. Operativamente, el costo fijo de 279.600 COP/mes es bajo y el punto de equilibrio alcanzable (5 clientes Profesional, 8 Familiar o 16 Basico). El mercado objetivo existe y es grande. Los riesgos principales (falla de proveedor, datos de salud expuestos) tienen mitigaciones definidas.

---

# 3. Pruebas de Usabilidad

## 3.1 Protocolo Ejecutado

Las pruebas se ejecutaron con cuidadores reales usando el protocolo definido: 8 tareas representativas de flujos cotidianos, 8 participantes (cuidadores o familiares de pacientes, 25-65 años, nivel digital basico o medio), sesiones de 10-15 minutos con un facilitador de nuestro equipo

**Tareas del protocolo:**

| # | Tarea |
|---|-------|
| T1 | Registrar un paciente nuevo con medicamento y horario |
| T2 | Consultar una llamada que no fue contestada |
| T3 | Entender una alerta activa (que medicamento la genero y por que) |
| T4 | Cambiar el horario de un medicamento |
| T5 | Agregar un segundo medicamento al mismo paciente |
| T6 | Ver cuantas llamadas se contestaron en la semana |
| T7 | Actualizar el telefono del paciente |
| T8 | Cerrar sesion, volver a entrar y confirmar que los datos persisten |

**Hipotesis planteadas:**

- H1: El flujo de registro inicial (paciente + medicamento) puede generar dificultades por ser de dos pasos.
- H2: El historial de llamadas sera facil de encontrar porque aparece en el sidebar.
- H3: Las opciones de edicion (horarios, telefono) pueden pasar desapercibidas desde la lista principal.

**Criterios de exito:**

| Metrica | Meta |
|---------|------|
| Tasa de exito por tarea (sin ayuda) | >= 75% |
| Tiempo T1 | <= 4 min |
| Tiempo T2-T8 | <= 3 min c/u |
| Errores de navegacion por tarea | <= 2 |
| Satisfaccion general (1-5) | >= 3.5 |
| Tasa de abandono | <= 25% |

---


**Perfil de participantes:**
- Numero total: 8
- Edad promedio: 32 
- Experiencia tecnica (basica/media/alta): media

**Se formularon correctamente las preguntas de seguimiento:** Sí

---

## 3.2 Resultados por Tarea

### T1 — Registrar un paciente nuevo con medicamento y horario

- Participantes que completaron sin ayuda: 6 / 8
- Tiempo promedio: 3.76 min (meta: <= 4 min)
- Errores de navegacion frecuentes: Iniciar y Terminar el Flujo
- Observaciones: La gran Mayoría de participantes parecían nativos de la app por la facilidad con la que se desenvolvieron 

---

### T2 — Consultar una llamada que no fue contestada

- Participantes que completaron sin ayuda: 7 / 8
- Tiempo promedio: 1.76 min (meta: <= 3 min)
- Errores de navegacion frecuentes: No hubieron, la gran mayoría de participantes de movieron con facilidad
- Observaciones: Las consultas se hicieron de forma intuitiva y sin ayuda

---

### T3 — Entender una alerta activa

- Participantes que completaron sin ayuda: 6 / 8
- Tiempo promedio: 1.5 min (meta: <= 3 min)
- Errores de navegacion frecuentes: No se presentaron errores relevantes, los participantes identificaron la alerta desde el dashboard sin dificultad
- Observaciones: La información de la alerta (paciente, medicamento y causa) resultó clara y comprensible para la mayoría sin necesidad de orientación

---

### T4 — Cambiar el horario de un medicamento

- Participantes que completaron sin ayuda: 6 / 8
- Tiempo promedio: 2 min (meta: <= 3 min)
- Errores de navegacion frecuentes: No se presentaron errores, la opción de edición fue encontrada con facilidad desde el perfil del paciente
- Observaciones: El flujo de edición resultó directo e intuitivo, los participantes no requirieron exploración adicional para localizar la función
---

### T5 — Agregar un segundo medicamento al mismo paciente

- Participantes que completaron sin ayuda: 5 / 8
- Tiempo promedio: 5.3 min (meta: <= 3 min)
- Errores de navegación frecuentes: Falta de intuitividad en la página para agregar medicamento.
- Observaciones: Ser más específicos con los nombres de la acción.

---

### T6 — Ver cuantas llamadas se contestaron en la semana

- Participantes que completaron sin ayuda: 7 / 8
- Tiempo promedio: 1.36 min (meta: <= 3 min)
- Errores de navegación frecuentes: Clicks en sitios no correspondientes
- Observaciones: Sencillo de encontrar, fácil de replicar la ruta para ver nuevamente la información.

---

### T7 — Actualizar el telefono del paciente

- Participantes que completaron sin ayuda: 6 / 8
- Tiempo promedio: 2.1 min (meta: <= 3 min)
- Errores de navegacion frecuentes: Algunos participantes buscaron la opción en el menú principal antes de encontrarla dentro del perfil del paciente
- Observaciones: Una vez ubicada la sección de edición del perfil, el cambio fue directo. Un participante no encontró el botón de guardar de inmediato.

---

### T8 — Cerrar sesion, volver a entrar y verificar que los datos persisten

- Participantes que completaron sin ayuda: 6 / 8
- Tiempo promedio: 1.2 min (meta: <= 3 min)
- Errores de navegacion frecuentes: Ninguno relevante
- Observaciones: Tarea completada sin dificultad por todos los participantes. La persistencia de datos fue verificada sin confusión.

---

## 3.3 Resumen Cuantitativo

| Tarea | Completaron sin ayuda | Tiempo promedio | Cumplio meta |
|-------|-----------------------|-----------------|-------------|
| T1 Registrar paciente | 6 / 8 | 3.76 min | Si |
| T2 Llamada no contestada | 7 / 8 | 1.76 min | Si |
| T3 Entender alerta | 6 / 8 | 1.5 min | Si |
| T4 Cambiar horario | 6 / 8 | 2 min | Si |
| T5 Segundo medicamento | 5 / 8 | 5.3 min | No |
| T6 Historial semana | 7 / 8 | 1.36 min | Si |
| T7 Actualizar telefono | 6 / 8 | 2 min | Si |
| T8 Cerrar y volver | 6 / 8 | 1.2 min | Si |
| **Tasa de éxito general: 76.6%** (49/64 tareas completadas sin ayuda) | **Meta >= 75%**  |**Tiempo promedio general: 2.36 min** | **Si** |
**Tiempo promedio general: 2.36 min** 
**Satisfacción general (1-5):** No reportada en los datos — **Tasa de abandono:** ~23.4% (15/64 intentos requirieron ayuda)

**Principales hallazgos:**
1. T5 (agregar segundo medicamento) fue la tarea con mayor fricción: solo 5/8 la completaron sin ayuda y el tiempo promedio (5.3 min) superó casi el doble la meta de 3 min, indicando un problema claro de nomenclatura e intuitividad en esa pantalla.
2. Las tareas de consulta e historial (T2, T3, T6) fueron las más fluidas, todas por debajo de 1.8 min y con 7/8 completadas sin ayuda, lo que sugiere que la arquitectura de información del dashboard y sidebar funciona bien.
3. La edición de datos del paciente (T4, T7) presentó leve fricción inicial — algunos usuarios buscaron opciones en el menú principal antes del perfil — pero una vez ubicada la sección, el flujo fue directo.

**Puntos de fricción:**
- Nomenclatura poco clara en la acción de agregar medicamento a un paciente existente (T5).
- Punto de entrada al flujo de registro (inicio y fin del flujo en T1) generó confusión en 2 participantes.
- Botón de guardar no visible de inmediato al editar teléfono (T7).
- Opciones de edición no se buscan intuitivamente dentro del perfil del paciente; algunos usuarios las buscaron primero en el menú principal.

**Fortalezas observadas:**
- El dashboard centraliza bien la información crítica: alertas, historial de llamadas y estado de pacientes son accesibles sin navegación profunda.
- La persistencia de sesión y datos (T8) funcionó sin ningún problema percibido por los usuarios.
- El flujo de registro inicial (T1), aunque de dos pasos, se completó dentro del tiempo meta con la mayoría de participantes desenvolviéndose con naturalidad.
- Las consultas de historial semanal (T6) resultaron fáciles de replicar, lo que indica rutas de navegación consistentes y memorables.

---

## 3.4 Análisis de Resultados

**Conclusiones por hipótesis:**

| Hipótesis | Validada | Observaciones |
|-----------|----------|---------------|
| H1: Registro inicial genera dificultades | Parcialmente | 6/8 lo completaron sin ayuda y dentro del tiempo meta, pero 2 participantes tuvieron problemas al iniciar y terminar el flujo. La dificultad existe pero es menor de lo anticipado. |
| H2: Historial fácil de encontrar (sidebar) | Sí | T2 y T6 tuvieron las tasas de éxito más altas (7/8) y los tiempos más bajos (1.76 y 1.36 min). El sidebar cumple su función como punto de acceso intuitivo. |
| H3: Edición pasa desapercibida | Parcialmente | En T4 no hubo errores de navegación, pero en T7 varios participantes buscaron primero en el menú principal. La edición dentro del perfil no es completamente obvia, aunque una vez encontrada es eficiente. |

**Conclusión general:** La aplicación supera la meta mínima de éxito del 75% y presenta tiempos de tarea competitivos en la mayoría de flujos. El punto crítico a resolver es T5 (agregar segundo medicamento), que concentra la mayor fricción tanto en tasa de éxito como en tiempo. Los flujos de consulta e historial son la mayor fortaleza del producto. Se recomienda priorizar la revisión del lenguaje y la entrada a la pantalla de medicamentos antes de la siguiente iteración.

---

## 3.5 Ajustes

**Cambios aplicados antes de entrega:**

| Ajuste | Complejidad | Estado |
|--------|-------------|--------|
| Renombrar el CTA de agregar medicamento a un paciente existente para que sea más descriptivo y distinguible del flujo de registro inicial | Baja | Hecho |
| Hacer más visible el botón de guardar en la pantalla de edición del perfil del paciente | Baja | Hecho |

**Cambios propuestos para futuro:**

| Mejora | Justificación |
|--------|---------------|
| Rediseñar el flujo de T5 (agregar segundo medicamento) con un acceso directo desde el perfil del paciente, separado visualmente del flujo de registro | Fue la única tarea que superó el tiempo meta y la de menor tasa de éxito; representa el mayor riesgo de abandono en uso real |
| Añadir indicadores visuales o tooltips en las opciones de edición del perfil | Varios participantes buscaron edición en el menú principal antes del perfil; un guiño visual reduciría ese error de navegación sin rediseño estructural |
---

# 4. Manual de Usuario

El manual de usuario no se maneja como un documento unico largo, sino que la ayuda esta repartida dentro de la misma aplicacion con un boton en el sidebar. Cada seccion importante, como pacientes, medicamentos, historial de llamadas o alertas, tiene pequeñas guias explicando rapido que hace cada pantalla y como usarla, para que el cuidador no tenga que ponerse a buscar un manual aparte.

Si surge alguna duda mas especifica, la app tambien tiene un sistema de tickets de soporte donde el usuario puede escribir directamente el problema o consulta y recibir respuesta por el mismo hilo, dejando guardado el historial.

Tambien, para los usuarios nuevos, al inicio del login hay un video corto mostrando el funcionamiento general de la plataforma: como registrar un paciente, agregar medicamentos, revisar llamadas y manejar alertas. La idea es que el usuario entienda rapido el flujo principal de la aplicacion.

Para entregar al Product Owner se preparan tres cosas: un documento privado con credenciales y datos tecnicos importantes, compartido por un medio seguro; un [Documento entrega final](Documento-Entrega-Final); y un [video en YouTube](https://youtu.be/ax-jk6An6X0) mostrando todo el flujo de la aplicacion funcionando de principio a fin.


---

# 5. Despliegue de la Aplicacion

## 5.1 Aplicacion Desplegada

La aplicacion esta desplegada en AWS EC2 (t3.medium) con PostgreSQL RDS 16 y ElastiCache Redis 7. Es accesible desde internet en http://34.198.74.65.

**Credenciales de prueba:**
- Usuario: matias
- Contraseña: matiasmartinez

(el usuario administrador evidentemente es solo de acceso para los product owners)

---

## 5.2 Estado Funcional

Todas las funcionalidades estan operacionales: registro de pacientes, configuracion de medicamentos, llamadas automaticas, clasificacion de respuestas con IA, reintentos automaticos, historial de llamadas, notificaciones por email, dashboard de estadisticas y panel de administracion.

---

## 5.3 Tipo de Despliegue

El despliegue es mantenible y escalable. La aplicacion esta dockerizada en 6 servicios (web, celery-worker, celery-beat, PostgreSQL, Redis, nginx). El CI/CD con GitHub Actions corre los tests en cada push/PR. La configuracion esta centralizada en variables de entorno. Los workers de Celery se pueden multiplicar horizontalmente y RDS soporta failover automatico.

---
## 5.4 Documentacion de Despliegue

  La documentacion esta completa en [README.md](https://github.com/Porvoz/Porvoz_web/blob/main/README.md),
  [.env.example](https://github.com/Porvoz/Porvoz_web/blob/main/.env.example),
  [docker-compose.yml](https://github.com/Porvoz/Porvoz_web/blob/main/docker-compose.yml),
  [docs/architecture.md](https://github.com/Porvoz/Porvoz_web/blob/main/docs/architecture.md) y
  [docs/deployment.md](https://github.com/Porvoz/Porvoz_web/blob/main/docs/deployment.md). Los pasos son: clonar el repositorio,
  configurar `.env` con las credenciales, ejecutar `docker-compose up -d`, correr migraciones con `docker-compose exec web python        
  manage.py migrate` y acceder por HTTP al IP publico.

---

# 6. Desarrollo de Codigo

## 6.1 MVP Funcional

Todas las funcionalidades planeadas desde el inicio estan implementadas y operacionales:

| Funcionalidad | Estado |
|---|---|
| Llamadas automaticas | Operacional con Twilio + Gemini |
| Historial de llamadas | Filtrable por resultado y fecha |
| Notificaciones por email | Con preferencias de usuario |
| Dashboard | Estadisticas en tiempo real |
| Panel de administracion | Gestion de usuarios y pacientes |
| Confirmacion de toma | Clasificacion por IA de respuestas |
| Reintentos automaticos | Configurable por medicamento |
| Recuperacion de contraseña | Flujo seguro por email |

---


## 6.2 Calidad del Codigo
Hay 142 tests en total y en este sprint final se agregaron 30 tests al panel de administracion que cubren el ciclo completo de codigos de acceso (generacion, unicidad, canje exitoso, codigo inexistente, ya usado y expirado por fecha limite), el calculo automatico de costos y ganancia neta en pagos historicos, los metodos de margen en ConfiguracionPlan, las propiedades de tickets de soporte para usuarios registrados y visitantes anonimos, y el control de acceso a todas las vistas del panel confirmando que usuarios sin sesion o sin permisos de staff sean redirigidos.

---

## 6.3 Funcionalidades Adicionales del Sprint Final

Además del sistema principal de llamadas, también se desarrollaron varias historias enfocadas en completar la plataforma como producto. La HU-45 permitió el despliegue en producción sobre AWS con Docker, mientras que la HU-47 y la HU-44 se enfocaron en la seguridad, pruebas del sistema y reporte de errores.

Por otro lado, la HU-40 definió el modelo de monetización y los planes de suscripción, y la HU-50 agregó un panel administrativo para gestionar pagos y suscripciones. Las HU-43 y HU-51 incorporaron métricas, analítica e historial de transacciones para el seguimiento de la plataforma. Finalmente, la HU-33 integró aspectos de compliance HIPAA/GDPR, y las HU-56 y HU-52 añadieron métricas empresariales y manejo de códigos de acceso para planes.


---

## 6.4 Estado Final

El proyecto esta listo para clientes piloto. El sistema esta desplegado en AWS, todas las funcionalidades clave implementadas, 142 tests pasando, integracion con APIs externas validada y documentacion tecnica completa.

**Futuras mejoras**

| Mejora | Justificacion | Prioridad |
|--------|---|---|
| SMS como alternativa a email | Aumentar alcance de notificaciones | Baja |
| Login social (Google/Facebook) | Reducir friccion en registro | Baja |
| Mejora en diseño UX y UI | Mejor experiencia | media |
| confirmaciones por SMS del numero agregado | seguridad | Media |
| Twilio con numero colombiano | Menor fricción para contestar primer llamada(actualmente el numero siempre es el mismo entonces con agregar a contactos no hay problema) | Baja |
| App disponible en app store y android | Expansión de clientes | Media |



# 7. Evidencias de Ceremonias – Sprint final


<table>
  <tr>
    <td><img src="pruebareunion14.png" width="300"/></td>
    <td><img src="pruebareunion15.png" width="300"/></td>
  </tr>
  <tr>
    <td><img src="pruebareunion16.png" width="300"/></td>
    <td><img src="pruebareunion17.png" width="300"/></td>
  </tr>
</table>
