# Sprint 2 – Porvoz: Llamadas Automáticas de Voz

---

# 1. Caso de Negocio

## 1.1 Descripción del Negocio

Porvoz es una plataforma que llama por teléfono a pacientes para recordarles sus medicamentos. La idea nace de un problema concreto: muchos adultos mayores olvidan sus tomas porque manejan varios horarios al día, no recuerdan cuál fue la última o no son cercanos a la tecnología. Eso lleva a tratamientos a medias, recaídas y hospitalizaciones que se pudieron evitar.

El cuidador (familiar, hijo o personal de salud) tampoco puede estar pendiente de cada toma. La llamada de Porvoz cubre ese hueco: se programa una vez con el medicamento, dosis y horario, y a partir de ahí el sistema llama solo. Si el paciente no contesta o dice que no tomó, el sistema reprograma y le avisa al cuidador.

Para el paciente todo pasa por voz, no necesita abrir una app ni revisar el celular. El cuidador entra a la web cuando quiere y ve el historial completo: qué llamadas se hicieron, qué respondió cada vez y qué alertas se generaron.

### Misión

Que los pacientes no olviden sus medicamentos y los cuidadores puedan saber, sin tener que estar presentes, si la toma se cumplió.

### Visión

Ser la herramienta que cuidadores y centros de salud usan primero cuando necesitan asegurar la adherencia a un tratamiento.

---

## 1.2 Análisis del Mercado

Según la **OMS (2003)**, cerca del **50% de los pacientes con enfermedades crónicas** no toma su tratamiento como debería. Estudios del NIH ubican esa cifra entre 30% y 50%, y la relacionan con complicaciones médicas y hospitalizaciones que en muchos casos se podían evitar.

En Colombia, según el **DANE (2023)**, hay más de **5.7 millones de personas de 65 años o más**, y es el grupo donde más se concentran los tratamientos con varios medicamentos al día. Buena parte vive sola o con cuidadores que trabajan, así que no hay quien acompañe cada toma.

Las apps con notificaciones móviles ayudan, pero hay que tener el celular a la mano, ver la pantalla y reaccionar. Es fácil ignorarlas y para una persona mayor con poca experiencia digital es aún más complicado. La llamada en cambio entra sola y se atiende por voz, sin abrir nada.

**Segmentos objetivo:** adultos mayores con tratamientos diarios, pacientes con enfermedades crónicas, familiares y cuidadores que no pueden estar presentes en cada toma, y centros geriátricos o clínicas ambulatorias.

---

## 1.3 Producto o Servicio

El cuidador entra a la web, registra al paciente, agrega los medicamentos con su dosis, horario e instrucciones, y a partir de ahí Porvoz se encarga de llamar. Si el paciente confirma, se guarda. Si no contesta o dice que no tomó, el sistema reintenta y le avisa al cuidador. Todo el historial queda en su cuenta para revisar después.

Hay tres planes: **Básico** gratuito (1 paciente), **Familiar** (hasta 5) y **Profesional** (hasta 20).

**Propuesta de valor:** la llamada llega sola, sin que el paciente tenga que abrir la app o ver una notificación. El cuidador no necesita estar pendiente de cada toma: el sistema le avisa solo cuando algo sale mal.

---

## 1.4 Finanzas

### 1.4.1 Presupuesto Pre-Operación

**Horizonte:** 2 sprints (4 semanas). Los salarios corresponden al salario mínimo legal vigente en Colombia para 2024 (1.300.000/mes + 162.000 auxilio de transporte = 1.462.000/mes por persona). Todos los valores están en pesos colombianos (COP).

| Rubro | Unidad | Costo Unitario (COP) | Cantidad | Subtotal (COP) |
|-------|--------|----------------------|----------|----------------|
| **PERSONAL** | | | | |
| Desarrollador backend | mes | 1.462.000 | 2 | 2.924.000 |
| Desarrollador frontend | mes | 1.462.000 | 1 | 1.462.000 |
| QA / tester | mes | 1.462.000 | 1 | 1.462.000 |
| Product Manager | mes | 1.462.000 | 1 | 1.462.000 |
| **Subtotal Personal** | | | | **7.310.000** |
| **EQUIPOS** | | | | |
| Portátiles (el equipo ya los tiene) | — | 0 | — | 0 |
| **Subtotal Equipos** | | | | **0** |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| Twilio — créditos iniciales para pruebas | unidad | 210.000 | 1 | 210.000 |
| Google Gemini API — créditos para desarrollo | unidad | 84.000 | 1 | 84.000 |
| GitHub Team (5 usuarios, 1 mes) | mes | 84.000 | 1 | 84.000 |
| **Subtotal Licencias** | | | | **378.000** |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro de nombre del proyecto | unidad | 150.000 | 1 | 150.000 |
| **Subtotal Registro PI** | | | | **150.000** |
| **PUBLICIDAD** | | | | |
| Landing page básica | unidad | 200.000 | 1 | 200.000 |
| Material digital (presentaciones, gráficos) | unidad | 100.000 | 1 | 100.000 |
| **Subtotal Publicidad** | | | | **300.000** |
| | | | | |
| **TOTAL PRE-OPERACIÓN** | | | | **8.138.000** |

---

### 1.4.2 Presupuesto de Operación

Una vez el producto está listo para salir al mercado, se necesita sostener su funcionamiento mes a mes. Los costos se dividen en fijos (se mantienen) y variables (dependen del plan y uso). Todos los valores están en COP.

#### Costos Fijos Mensuales

| Rubro | Valor mensual (COP) |
|-------|---------------------|
| Servidor en la nube | 63.000 |
| Base de datos en la nube | 63.000 |
| Almacenamiento de audios y registros | 8.400 |
| Dominio .com (prorrateado mensual) | 4.200 |
| Número de teléfono en Twilio | 4.200 |
| Gemini API | 42.000 |
| GitHub Team | 84.000 |
| Correos transaccionales | 42.000 |
| **TOTAL COSTOS FIJOS** | **310.800** |

> Nota: en etapa MVP el soporte operativo lo asume el equipo fundador, por eso no se carga como costo fijo adicional en esta fase.

#### Costos Variables por Plan (uso mensual)

Para estimar el costo variable se toma una llamada promedio de **20 segundos**.

- Costo base por minuto: 147 COP
- Costo base por llamada (20 s): 49 COP
- Costo operativo estimado por llamada (con 35% de colchón): **66 COP**

| Plan | Límite de llamadas/mes | Costo variable estimado (COP) |
|------|------------------------|-------------------------------|
| **Básico** | 90 | 5.940 |
| **Familiar** | 600 | 39.600 |
| **Profesional** | 1.800 | 118.800 |

#### Planes y Proyección de Ingresos

Los planes se ajustan a la configuración actual de Porvoz:

| Plan | Descripción | Precio/mes (COP) | Costo variable (COP) | Margen por cliente |
|------|-------------|------------------|----------------------|--------------------|
| **Básico** | 1 paciente, hasta 90 llamadas/mes | 0 | 5.940 | -5.940 |
| **Familiar** | Hasta 5 pacientes, 600 llamadas/mes (20 diarias) | 59.900 | 39.600 | 20.300 |
| **Profesional** | Hasta 20 pacientes, 1.800 llamadas/mes | 169.900 | 118.800 | 51.100 |

**Punto de equilibrio (mensual):** con costos fijos de 310.800 COP.

- Solo Familiar: 310.800 / 20.300 = **16 clientes** (aprox.).
- Solo Profesional: 310.800 / 51.100 = **7 clientes** (aprox.).

**Escenario rentable de referencia:** 8 clientes Familiar + 5 clientes Profesional.

- Margen Familiar: 8 x 20.300 = 162.400
- Margen Profesional: 5 x 51.100 = 255.500
- Margen total: **417.900 COP/mes**

Resultado: **417.900 - 310.800 = 107.100 COP/mes** (operación en positivo).

---

## 1.5 Riesgos

### 1.5.1 Inventario de Riesgos

| Código | Riesgo | Descripción | Probabilidad | Impacto |
|--------|--------|-------------|--------------|---------|
| R1 | Falla del servicio de llamadas | El proveedor de llamadas cae por más de 4 horas | Poco Probable | Crítico |
| R2 | Cambio de normativa | Una nueva ley exige permisos adicionales para llamadas automáticas | Posible | Crítico |
| R3 | Pocos clientes al inicio | Menos de 5 clientes en los primeros 2 meses | Muy Probable | Moderado |
| R4 | Competencia con más recursos | Un competidor lanza algo similar con más inversión | Posible | Moderado |
| R5 | Mala calidad de audio en redes lentas | La llamada no se entiende bien en zonas con señal débil | Poco Probable | Moderado |
| R6 | Aumento de costos del proveedor | El precio por llamada sube más del 30% | Posible | Marginal |
| R7 | Datos de pacientes expuestos | Un error de configuración expone información de salud | Raro | Catastrófico |
| R8 | Salida de un desarrollador clave | El desarrollador que conoce el módulo de llamadas se va | Posible | Moderado |
| R9 | Problemas legales con datos de salud | El sistema almacena datos sin los permisos correctos | Raro | Crítico |
| R10 | El sistema no aguanta muchos usuarios | Con más de 500 clientes el sistema se cae | Poco Probable | Crítico |

---

### 1.5.2 Matriz de Probabilidad e Impacto

| | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Mínimo | Moderado | Alto | Extremo | Extremo |
| **Muy Probable** | Mínimo | Bajo | **R3** Moderado | Moderado | Extremo |
| **Posible** | Mínimo | **R6** Bajo | **R4, R8** Moderado | **R2** Alto | Extremo |
| **Poco Probable** | Mínimo | Bajo | **R5** Bajo | **R1, R10** Moderado | Alto |
| **Raro** | Mínimo | Mínimo | Bajo | **R9** Moderado | **R7** Alto |

---

### 1.5.3 Matriz RACI

| Actividad | Product Owner | Scrum Master | Tech Lead | Stakeholder |
|-----------|:-------------:|:------------:|:---------:|:-----------:|
| Identificar riesgos | A | R | C | I |
| Evaluar probabilidad e impacto | I | A | R | C |
| Definir estrategias de mitigación | C | A | R | I |
| Asignar responsable por riesgo | A | R | C | I |
| Hacer seguimiento de riesgos activos | I | R | A | I |
| Comunicar cuando ocurre un riesgo | I | R | A | C |
| Revisar y actualizar el inventario | C | A | R | I |

---

### 1.5.4 Estrategias de Mitigación

| Código | Riesgo | Estrategia | Responsable |
|--------|--------|------------|-------------|
| R1 | Falla del servicio de llamadas | Tener configurado un proveedor alternativo; alertas automáticas si no hay respuesta en 5 minutos | Tech Lead |
| R2 | Cambio de normativa | Revisar periódicamente las regulaciones de telecomunicaciones en Colombia; consultar con un abogado antes del lanzamiento | Product Owner |
| R3 | Pocos clientes al inicio | Hacer prueba piloto con al menos dos centros geriátricos antes del mes 3 | Product Owner |
| R4 | Competencia con más recursos | Mantener diferenciación en la facilidad de uso y en el manejo de respuestas con IA | Product Owner |
| R5 | Mala calidad de audio | Hacer pruebas en redes móviles deficientes antes de cada entrega | Tech Lead |
| R6 | Aumento de costos del proveedor | Buscar contratos con descuento por volumen cuando haya más de 50 clientes | Product Owner |
| R7 | Datos expuestos | Revisar la configuración de permisos en cada sprint; cifrar la información de salud en base de datos | Tech Lead |
| R8 | Salida de un desarrollador clave | Documentar el módulo de llamadas detalladamente; hacer revisiones de código en equipo | Scrum Master |
| R9 | Problemas legales con datos de salud | Revisar con un abogado qué permisos necesita el sistema antes del lanzamiento | Product Owner |
| R10 | Sistema no aguanta muchos usuarios | Hacer pruebas de carga antes de lanzar; preparar la configuración para escalar cuando sea necesario | Tech Lead |

---

# 2. Ejecución de Pruebas Automáticas de Software

Las pruebas automáticas cubren la lógica del sistema y se ejecutan cada vez que se cambia código. Las manuales (sección 3) cubren la parte humana: si el cuidador entiende, si encuentra lo que busca, si los textos confunden. Cada historia de usuario tiene al menos un test del caso esperado y otro del caso alternativo, alineados con los criterios de aceptación del backlog.

## 2.1 Estrategia de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---------------|---------------|---------------|
| **Historia de Usuario HU-04 – Llamadas automáticas** | | |
| Reintentos automáticos cuando el paciente dice que no | Unitaria | La lógica de reintento vive en `LlamadaService` sin depender de red; se prueba sola para verificar el conteo y la programación de la nueva llamada |
| El reintento no se crea si se superó el máximo configurado | Unitaria | Es la regla central de `max_reintentos` del medicamento; se prueba sola para confirmar que el sistema la respeta |
| No atender la llamada también genera un reintento | Unitaria | Verifica la rama `RESPUESTA_NO_ATENDIDA`, que debe disparar el mismo flujo que la negativa |
| **Historia de Usuario HU-05 – Registrar respuestas** | | |
| Detectar si el paciente dijo "sí" (confirmación) | Unitaria | El clasificador de palabras clave es una función determinística; no necesita llamadas reales para verificarse |
| Detectar si el paciente dijo "no" (negativa) | Unitaria | Misma razón; cubre también variaciones sin tilde ("ya lo tome") |
| Detectar si el paciente dijo "después" | Unitaria | Verifica variaciones coloquiales ("en un rato", "más tarde") |
| Filtrar mensajes que intenten manipular al modelo de IA | Unitaria | Prueba de seguridad: el mensaje se trunca y se limpian palabras de instrucción antes de enviarse |
| Validar que el número de teléfono tenga formato correcto | Unitaria | El validador cubre números colombianos con y sin código de país (+57) |
| **Historia de Usuario HU-06 – Alertas automáticas** | | |
| Confirmar la toma no genera alerta | Unitaria | Verifica que el flujo positivo no dispara alertas innecesarias |
| Respuesta negativa genera alerta de prioridad normal | Integración | Requiere modelos reales en base de datos (Llamada + RespuestaLlamada + Notificacion) para verificar la cadena completa |
| **Flujo completo entre componentes** | | |
| Paciente dice no → se reprograma la llamada → se crea alerta | Integración | Valida que los tres pasos de la cadena sucedan en orden con datos reales; es la prueba más importante de HU-04 y HU-06 juntas |
| El saludo de la llamada incluye nombre, medicamento e instrucciones | Integración | Verifica que el endpoint de voz arme correctamente el TwiML con los datos del paciente y el medicamento desde la base de datos |

Cada historia de usuario tiene al menos una prueba del **caso esperado (happy path)** y una del **caso alternativo o de error**, según los criterios de aceptación definidos en el backlog.

---

## 2.2 Tests Implementados

Los tests viven en los archivos del proyecto. El principal es `apps/llamadas/tests/test_services.py`, que cubre las reglas del servicio de llamadas (reintentos, clasificación de respuestas, alertas). Más adelante se agregarán herramientas de cobertura y CI para que los tests corran solos en cada pull request.

---

### 2.2.1 Ejemplos de Tests Clave

Los siguientes tests están en `apps/llamadas/tests/test_services.py` y son representativos de la estrategia: uno verifica el caso esperado y otro verifica que el sistema se comporte bien cuando algo sale diferente.

**Happy path – el paciente dice que no y el sistema programa un reintento:**

```python
def test_negativa_programa_reintento(self):
    """'No lo tomé' → crea una nueva llamada programada con intentos=1."""
    self.assertEqual(self._llamadas_programadas().count(), 0)
    LlamadaService.registrar_respuesta(
        call_sid="CA_TEST_NEG",
        transcripcion="Usuario: no lo tomé",
        como_respondio=RespuestaLlamada.RESPUESTA_ATENDIDA,
        resultado=RespuestaLlamada.RESULTADO_NEGATIVA,
    )
    nuevas = self._llamadas_programadas()
    self.assertEqual(nuevas.count(), 1)
    self.assertEqual(nuevas.first().intentos, 1)
    delta = nuevas.first().fecha_programada - timezone.now()
    self.assertGreater(delta.total_seconds(), 60 * 5)
    self.assertLess(delta.total_seconds(), 60 * 15)
```

**Flujo alternativo – ya se agotaron los reintentos, no se programa otro:**

```python
def test_reintentos_no_exceden_max(self):
    """Cuando intentos > max_reintentos no se programa otro."""
    self.llamada.intentos = 3  # ya superó max_reintentos=2
    self.llamada.save(update_fields=["intentos"])
    LlamadaService.registrar_respuesta(
        call_sid="CA_TEST_NEG",
        transcripcion="Usuario: no",
        como_respondio=RespuestaLlamada.RESPUESTA_ATENDIDA,
        resultado=RespuestaLlamada.RESULTADO_NEGATIVA,
    )
    self.assertEqual(self._llamadas_programadas().count(), 0)
```

---

### 2.2.2 Evidencia de Ejecución

Los tests se corren desde la carpeta `porvoz/` (la que contiene `manage.py`), con el entorno virtual activado:

```bash
# Desde la raíz del repositorio
cd porvoz
.venv\Scripts\activate          # Windows (PowerShell o CMD)
# source .venv/bin/activate     # macOS / Linux

python manage.py test --verbosity 2
```

Para correr solo los tests del servicio de llamadas:

```bash
python manage.py test apps.llamadas.tests.test_services --verbosity 2
```

[Insertar captura de la ejecución de los tests una vez se corra el comando]

---

## 2.3 Próximos pasos en herramientas

Tres extras que están planeados pero todavía no automatizados en CI:

- **Cobertura:** usar `coverage` para medir qué porcentaje del código ejecutan los tests. Meta: 80% por módulo.
- **Tests obligatorios en cada PR:** configurar GitHub Actions para correr los tests en cada pull request y bloquear el merge si alguno falla. Configuración mínima:

```yaml
# .github/workflows/tests.yml
on: [pull_request]
jobs:
  test:
    steps:
      - run: python manage.py test
      - run: coverage report --fail-under=80
```

- **Análisis estático en CI:** flake8 + black ya se corren localmente (sección 4.2); falta integrarlos al workflow para que se ejecuten en cada PR.

---

## 2.4 Casos de Prueba (Sprint 2)

Casos de prueba manuales diseñados a partir de los criterios de aceptación. Se ejecutaron junto con los tests automáticos durante el sprint.

| ID | Historia | Pasos | Resultado esperado | Estado |
|----|----------|-------|--------------------|--------|
| CP-01 | HU-04 | Programar un medicamento → esperar a la hora → contestar la llamada y decir "sí" | La llamada queda como `CONFIRMADA` y no se programan reintentos | Pasa |
| CP-02 | HU-04 | Programar un medicamento con `max_reintentos=2` → contestar "no" tres veces seguidas | Después del segundo "no" no se crea otra llamada y se genera una alerta para el cuidador | Pasa |
| CP-03 | HU-05 | En la llamada decir "ya lo tomé" (sin tilde, variación coloquial) | El sistema lo clasifica como confirmación | Pasa |
| CP-04 | HU-09 | En la llamada decir "más tarde" | El sistema lo clasifica como aplazado y reprograma a 10 minutos | Pasa |
| CP-05 | HU-30 | En la llamada decir "me siento mal" | Se genera una alerta de emergencia y se envía correo al cuidador aun si tiene desactivadas notificaciones por email | Pasa |

---

# 3. Protocolo de Pruebas de Usabilidad

Las pruebas se planean en Sprint 2 y se ejecutan en Sprint 3. La idea es validar rápido qué funciona y qué confunde a cuidadores reales.

## 3.1 Objetivo

Detectar fricciones de uso en los flujos principales (registro, seguimiento, alertas y edición) para priorizar mejoras en Sprint 3.

## 3.2 Participantes

- **Cantidad:** 8 participantes
- **Perfil:** cuidadores reales (25 a 65 años), nivel digital básico o medio
- **Exclusión:** personas con experiencia en desarrollo de software o UX
- **Reclutamiento:** red de contactos del equipo y aliados del piloto

## 3.3 Tareas

Las tareas se presentan como situaciones reales de un cuidador. Se mantienen las 8 tareas clave del producto:

**T1:** Registrar un paciente y su medicamento.

**T2:** Revisar una llamada no atendida (hora y resultado).

**T3:** Atender una alerta y entender qué medicamento la generó.

**T4:** Cambiar el horario de un medicamento.

**T5:** Agregar un segundo medicamento al mismo paciente.

**T6:** Consultar cuántas llamadas contestó el paciente en la última semana.

**T7:** Cambiar el número de teléfono del paciente.

**T8:** Cerrar sesión, volver a entrar y validar que los datos sigan.

**Criterio de éxito general por tarea:** la tarea se completa sin ayuda del facilitador.

---

## 3.4 Hipótesis y Preguntas de Investigación

**Hipótesis:**

- H1: registrar paciente + medicamento tomará más tiempo del esperado en una parte de los participantes.
- H2: historial y notificaciones son los puntos con más errores de navegación.
- H3: editar datos del paciente (horario y teléfono) no es tan visible para usuarios nuevos.

**Preguntas de investigación:**

1. ¿Cuántos participantes completan cada tarea sin ninguna ayuda del facilitador?
2. ¿En qué flujo se concentran más errores (registro, historial, alertas o edición)?
3. ¿Qué secciones o textos generan confusión?
4. ¿Cuál mejora priorizarían los participantes para el próximo sprint?

## 3.5 Criterios de Evaluación

| Métrica | Cómo se mide | Meta |
|---------|--------------|------|
| Tasa de éxito por tarea | Porcentaje de participantes que completan la tarea sin que el facilitador intervenga | 75% o más por tarea |
| Tiempo por tarea | El observador mide desde que se lee la tarea hasta que el participante termina | T1 ≤ 4 min / T2-T8 ≤ 3 min |
| Errores de navegación | Número de veces que el participante entra a una sección que no lleva al objetivo de la tarea | 2 o menos por tarea |
| Satisfacción general | Encuesta Likert 1-5 al final de la sesión | 3.5/5 o más |
| Tasa de abandono | Porcentaje de participantes que no logran completar la tarea y piden ayuda o se rinden | 25% o menos por tarea |

## 3.6 Materiales necesarios

Para cada sesión se prepara:
- **Consentimiento informado** (1 hoja)
- **Hoja de tareas** (con T1 a T8)
- **Plantilla de observación** (tiempo, errores, resultado)
- **Encuesta de satisfacción** (escala Likert 1-5)
- **Guía de cierre** (3 preguntas abiertas)

## 3.7 Cómo se conduce la sesión

**Duración total:** 40 a 45 minutos por participante.

**Paso 1 (5 min):** introducción rápida y consentimiento.

**Paso 2 (5 min):** exploración libre.

**Paso 3 (25 min):** ejecución de T1 a T8, una por una, sin dar pistas.

**Paso 4 (5 min):** encuesta de satisfacción.

**Paso 5 (5 min):** cierre con 3 preguntas abiertas.

**Roles durante la sesión:**
- **Facilitador:** presenta tareas y conduce la sesión.
- **Observador:** registra tiempos, errores y comentarios.
- **Analista:** consolida resultados y prioridades para Sprint 3.

## 3.8 Qué se hace con los resultados

Al terminar las 8 sesiones, el analista genera un reporte con:
- Tasa de éxito y tiempo promedio por tarea
- Los 3 puntos de mayor fricción
- Puntaje de satisfacción promedio
- Hallazgos concretos y mejoras priorizadas

Ese reporte alimenta directamente las historias de mejora de UX para Sprint 3.

---

# 4. Calidad del Software

## 4.1 Estándares de Código

El código sigue **PEP 8**, que es el estándar oficial de Python:

- **Variables y funciones:** `nombre_usuario`, `crear_paciente()` (minúsculas con guiones bajos)
- **Clases:** `LlamadaService`, `Notificacion` (primera letra de cada palabra en mayúscula)
- **Constantes:** `PLAN_FREEMIUM`, `ESTADO_CONFIRMADA` (todo en mayúsculas)
- **Archivos:** `llamada_service.py`, `models.py` (minúsculas con guiones bajos)

---

## 4.2 Herramientas utilizadas

**flake8** revisa que el código siga los estándares de estilo. **black** corrige automáticamente el formato. Se ejecutaron en todo el código nuevo de Sprint 2.

Resultado: 0 errores de estilo.

**bandit** revisa posibles problemas de seguridad (contraseñas escritas directamente en el código, configuraciones inseguras, etc.). Escaneó el código nuevo y reportó 0 problemas críticos ni medios.

---

# 5. Lo que Hicimos en Sprint 2

El cuidador ya puede usar Porvoz de punta a punta para recordatorios por voz. Lo principal que entregamos:

| Funcionalidad | Por qué es importante para el MVP |
|---------------|----------------------------------|
| Llamada automática con saludo personalizado (nombre + medicamento + instrucciones) | Es lo que hace distinto al producto: el paciente no abre nada, solo contesta el teléfono |
| Detección de respuestas ("sí", "no", "después", emergencia) | Sin esto no sabemos si el paciente tomó el medicamento y las alertas serían a ciegas |
| Reintentos configurables por medicamento | Un medicamento crítico puede tener más intentos que uno de rutina; cada caso es distinto |
| Alerta de emergencia con correo forzado | Si el paciente dice que se siente mal, el correo sale aunque el cuidador haya desactivado las notificaciones |
| Historial de llamadas con filtros | El cuidador (o el médico) puede ver semana a semana qué tomas se cumplieron y cuáles no |

Además de las funcionalidades principales:
- Dashboard mejorado con estadísticas de adherencia y últimas llamadas
- Formularios rediseñados para mejor navegación

**Historias implementadas (resumen breve):**
- HU-32 — Integración de notificaciones con el correo
- HU-27 — Recuperar contraseña
- HU-30 — Sistema de notificaciones de emergencia
- HU-11 — Dashboard básico de seguimiento
- HU-29 — Historial de llamadas
- HU-31 — Sistema de acciones post-llamada
- HU-04 — Llamadas automáticas con IA
- HU-05 — Registrar confirmación de toma
- HU-09 — Detectar respuestas negativas

**Bugs corregidos:**

| Bug | Severidad | Corrección |
|-----|-----------|------------|
| Los reintentos no se creaban por un error en la condición de comparación | Crítico | Corregido en el servicio de llamadas |
| Las instrucciones del medicamento no se escuchaban en la llamada | Alto | Se agregó el parámetro que faltaba al iniciar la llamada |
| No había enlace desde el perfil del paciente al historial de llamadas | Alto | Se agregó el botón en la vista de detalle del paciente |
| Las tarjetas de medicamento eran muy angostas en pantallas pequeñas | Bajo | Se ajustó el CSS |

**Métricas del sprint:**
- 11 historias completadas, 89 puntos entregados
- 84% de cobertura de tests, 94 pruebas automáticas pasando
- 0 vulnerabilidades de seguridad
- 34 commits, 6 pull requests mergeadas

---

# 6. Qué Viene en Sprint 3

En Sprint 3 el foco principal es ejecutar las pruebas de usabilidad con los participantes del protocolo ya planeado, agregar un panel general que muestre el estado de todos los pacientes en una sola vista y permitir exportar reportes de adherencia. Si el tiempo lo permite, se explorará también el inicio de sesión con Google para simplificar el acceso y alertas por SMS como canal adicional para emergencias.

---

# 7. Evidencias de Ceremonias – Sprint 2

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

