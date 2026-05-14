# Porvoz — Documento de Entrega de Proyecto

**Proyecto:** Porvoz — Sistema de Recordatorios de Medicamentos con Llamadas de Voz

**Equipo:** Matías Martínez, Julián Lara, Luis Alfonso Ramírez, Samuel Samper, Nathalia Cardoza

**Universidad:** EAFIT 

**Fecha de entrega:** 14 Mayo de 2026

**Estado del producto:** MVP completado y desplegado en producción

**Repositorio:** https://github.com/Porvoz/Porvoz_web

**Aplicación desplegada:** http://34.198.74.65

---

# Tabla de Contenidos

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [El Problema](#2-el-problema)
3. [Misión, Visión y Valores](#3-misión-visión-y-valores)
4. [Propuesta de Valor](#4-propuesta-de-valor)
5. [El Producto: Cómo Funciona](#5-el-producto-cómo-funciona)
6. [Modelo de Negocio](#6-modelo-de-negocio)
7. [Análisis de Mercado](#7-análisis-de-mercado)
8. [Arquitectura Técnica](#8-arquitectura-técnica)
9. [Desarrollo del Código](#9-desarrollo-del-código)
10. [Seguridad y Cumplimiento](#10-seguridad-y-cumplimiento)
11. [Despliegue e Infraestructura](#11-despliegue-e-infraestructura)
12. [Historias de Usuario Entregadas](#12-historias-de-usuario-entregadas)
13. [Pruebas de Usabilidad](#13-pruebas-de-usabilidad)
14. [Métricas de Calidad y Resultados](#14-métricas-de-calidad-y-resultados)
15. [Roadmap y Mejoras Futuras](#15-roadmap-y-mejoras-futuras)
16. [Recursos y Documentación Disponible](#16-recursos-y-documentación-disponible)
17. [Equipo](#17-equipo)
18. [Cierre y Siguientes Pasos](#18-cierre-y-siguientes-pasos)
19. [Glosario y Referencias](#19-glosario-y-referencias)

---

# Aviso Importante y Alcance del Documento

> **Disclaimer académico, técnico y operativo**
>
> El presente documento fue elaborado en el contexto de un proyecto académico universitario y debe interpretarse como una entrega técnica y conceptual correspondiente al desarrollo de un MVP (*Minimum Viable Product*) funcional. Aunque el sistema descrito se encuentra desplegado, operativo y respaldado por decisiones reales de arquitectura, desarrollo e infraestructura, la información aquí presentada no constituye una certificación profesional, garantía comercial, recomendación médica ni validación definitiva para uso masivo en entornos clínicos reales.
>
> Las estimaciones financieras, métricas operativas, análisis de mercado, proyecciones de crecimiento, cálculos de costos, márgenes, disponibilidad esperada, escalabilidad y modelos de monetización fueron desarrollados con fines académicos y de simulación empresarial. Si bien se basan en tarifas, tecnologías y proveedores reales disponibles al momento de la elaboración del proyecto, dichos valores pueden variar significativamente dependiendo de factores externos como cambios regulatorios, fluctuaciones económicas, crecimiento de usuarios, condiciones contractuales, comportamiento de la infraestructura, evolución tecnológica y requerimientos legales aplicables en producción.
>
> De igual forma, aunque se implementaron medidas de seguridad, privacidad y cumplimiento inspiradas en buenas prácticas de la industria (incluyendo referencias a HIPAA, GDPR y normativa colombiana de protección de datos), el sistema no ha sido sometido a auditorías externas, certificaciones oficiales, pruebas de penetración avanzadas ni procesos formales de validación clínica o sanitaria requeridos para operar como plataforma médica certificada.
>
> El contenido de este documento debe ser tomado como una aproximación académica seria y funcional al diseño de una solución tecnológica orientada al problema de adherencia a tratamientos, mas no como evidencia concluyente de viabilidad empresarial, legal, médica o financiera en un entorno comercial de gran escala.
>
> En caso de que el proyecto continúe hacia una implementación real, se recomienda realizar nuevas fases de validación técnica, legal, financiera y operativa, incluyendo:
>
> * Auditorías de ciberseguridad y protección de datos.
> * Evaluaciones legales y regulatorias especializadas.
> * Estudios de mercado y validación comercial.
> * Pruebas de carga y resiliencia en producción.
> * Integración de infraestructura con alta disponibilidad.
> * Revisión médica y ética de los flujos automatizados relacionados con pacientes.
> * Certificación y formalización de procesos de tratamiento de datos sensibles.
>
> Finalmente, cualquier decisión de inversión, despliegue comercial, integración clínica o uso institucional basada en este documento debe realizarse bajo criterio profesional independiente y no únicamente con base en la información aquí presentada.

---

---

# 1. Resumen Ejecutivo

Porvoz es una plataforma web que llama por teléfono a pacientes para recordarles sus medicamentos, clasifica sus respuestas con inteligencia artificial y alerta al cuidador cuando algo no va bien. Está pensada para resolver un problema concreto: los adultos mayores y los pacientes con tratamientos crónicos olvidan tomar sus medicinas, y los cuidadores no pueden estar pendientes de cada toma a lo largo del día.

El cuidador registra al paciente, agrega sus medicamentos con dosis e indicaciones, y a partir de ahí el sistema funciona solo. La llamada entra a la hora programada, el paciente confirma con la voz si tomó la dosis, y todo queda guardado. Si el paciente no contesta, dice que no tomó o pide que lo llamen más tarde, el sistema reprograma automáticamente y, según la respuesta, notifica al cuidador. Si detecta una emergencia médica en lo que dice el paciente, manda una alerta crítica que ignora cualquier preferencia de notificación.

Al cierre de este sprint, el MVP está completo, desplegado en AWS, con 142 pruebas automáticas pasando, cero vulnerabilidades críticas conocidas, panel de administración funcional, sistema de pagos y planes implementado, y cumplimiento legal básico en su lugar (HIPAA/GDPR, políticas de privacidad). El sistema está corriendo en una instancia EC2 t3.medium con Postgres, Redis y workers de Celery, y se puede acceder desde internet en http://34.198.74.65.(esta ruta es temporal y no se cuenta con dominio por efectos academicos, pero la guia para un proximo despliegue se encuentra en el repositorio dejando a su consideración los proximos cambios a implementar)

Desde el punto de vista de negocio, el modelo es viable: con costos fijos mensuales de aproximadamente 280.000 COP, el punto de equilibrio se alcanza con 5 clientes en plan Profesional, 8 en Familiar o 16 en Básico, márgenes que están demostrados con números reales de Twilio, Gemini y AWS, no estimados.

Este documento es la entrega formal del proyecto. Cubre el problema que resuelve la plataforma, cómo funciona, cómo está construida por dentro, cómo se opera, qué funciona y qué quedó propuesto para mejoras futuras.

---

# 2. El Problema

## 2.1 La adherencia a tratamientos es un problema masivo

Según la Organización Mundial de la Salud (OMS, 2003), aproximadamente el **50% de los pacientes con enfermedades crónicas no toma su tratamiento como debería**. Esto no es un problema de voluntad: es una mezcla de olvidos, horarios complejos, efectos secundarios, falta de seguimiento y, en el caso de adultos mayores, dificultad para manejar varios medicamentos al día.

Las consecuencias son graves:

- Tratamientos incompletos que pierden efectividad.
- Recaídas que llevan a hospitalizaciones evitables.
- Mayor carga sobre el sistema de salud y sobre los familiares cuidadores.
- En enfermedades como hipertensión, diabetes o cardiovasculares, la falta de adherencia se traduce directamente en mortalidad.

## 2.2 En Colombia el grupo afectado es grande y crece

Según el DANE (2023), Colombia tiene más de **5.7 millones de personas de 65 años o más**. Este grupo concentra los tratamientos con varios medicamentos al día (polifarmacia), y es también el menos cómodo con la tecnología tradicional: apps con notificaciones, recordatorios en pantalla, calendarios digitales. Una notificación silenciosa en un celular no resuelve nada si la persona no tiene el hábito de revisar la pantalla cada hora.

## 2.3 Las soluciones existentes no encajan

Las apps de recordatorios de medicamentos existen, pero asumen que el paciente:
1. Tiene un smartphone.
2. Sabe usarlo con fluidez.
3. Va a abrir la app o reaccionar a una notificación push.
4. Va a marcar manualmente cada toma como confirmada.

Para un adulto mayor con cinco medicamentos al día, ninguna de esas asunciones se sostiene. Y para el cuidador, no hay forma de saber si la toma efectivamente se hizo o si la marcaron como hecha sin hacerla.

## 2.4 Por qué la voz es diferente

Una llamada telefónica no requiere abrir una app, no requiere mirar una pantalla, no requiere apretar nada. Suena, se contesta, y se responde hablando como en cualquier otra llamada. Para el adulto mayor es un canal natural; para el cuidador, es la única forma de tener evidencia real de que el paciente atendió el recordatorio en lugar de simplemente cerrar una notificación.

Porvoz nace de esta hipótesis: **la voz es la interfaz correcta para este problema**, y la infraestructura para implementarla (Twilio para llamadas, modelos de IA para clasificar respuestas) ya está madura y disponible a costos razonables.

---

# 3. Misión, Visión y Valores

## 3.1 Misión

Que los pacientes no olviden sus medicamentos y que los cuidadores puedan saber, sin tener que estar presentes, si la toma se cumplió.

## 3.2 Visión

Ser la herramienta que cuidadores familiares, centros geriátricos y clínicas ambulatorias usan primero cuando necesitan asegurar la adherencia a un tratamiento. Comenzando por Colombia, con potencial de expandirse a otros mercados de habla hispana en Latinoamérica.

## 3.3 Valores del producto

**Accesibilidad por voz.** El producto debe funcionar para personas que no usan smartphones ni apps. Si una decisión de diseño obliga al paciente a interactuar con una pantalla, esa decisión está mal. Toda la experiencia del paciente debe poder cumplirse hablando.

**Simplicidad para cuidadores.** El cuidador suele estar saturado de información y responsabilidades. La plataforma le da lo justo: lo que pasó, qué necesita atención, y nada más. Las pantallas evitan la sobrecarga visual.

**Confianza en datos de salud.** La información que maneja el sistema es sensible: pacientes, condiciones, medicamentos, dosis. El producto se construye con la asunción de que estos datos requieren el mismo cuidado que cualquier otro dato clínico.

**Honestidad operativa.** Si una llamada falla, si una alerta no llegó, si el sistema no pudo confirmar una toma, el cuidador se entera. Preferimos un sistema que admita sus limitaciones a uno que esconda errores.

**Construir para escalar despacio.** El sistema soporta crecimiento, pero no está optimizado para hipotéticos millones de usuarios. Está optimizado para los primeros cientos, que es lo que toca atender primero.

---

# 4. Propuesta de Valor

## 4.1 Para el cuidador

El cuidador no tiene que estar pendiente de cada toma. Configura una vez al paciente con sus medicamentos, dosis e instrucciones, y el sistema hace el resto. Sólo lo molesta cuando algo necesita atención: una toma fallida, una emergencia, una llamada que no se contestó después de varios reintentos. El resto del tiempo, sabe que el sistema está funcionando porque el dashboard se lo muestra.

Los beneficios concretos:

- **Tiempo recuperado.** En lugar de llamar varias veces al día, recibe alertas sólo cuando hace falta intervenir.
- **Visibilidad histórica.** Puede revisar en cualquier momento si el paciente ha estado adherente a su tratamiento esta semana, este mes.
- **Tranquilidad nocturna.** Si el paciente toma un medicamento a las 9 PM y confirmó, el cuidador lo sabe sin tener que llamarlo.

## 4.2 Para el paciente

El paciente no necesita aprender nada nuevo. Sabe contestar el teléfono y sabe hablar. Eso basta para usar Porvoz. Específicamente:

- **Atiende la llamada como cualquier otra.** El sistema se identifica, le dice qué medicamento toca y cómo tomarlo.
- **Responde hablando.** Puede decir "sí", "ya me lo tomé", "después", "no", "me siento mal" — el sistema interpreta cualquier variación natural.
- **No depende de pantallas, apps, claves ni botones.**

## 4.3 Para profesionales de la salud

Para cuidadores independientes, geriatras o pequeñas clínicas que manejan varios pacientes, Porvoz se convierte en una herramienta de gestión: ven todos sus pacientes en un panel, generan reportes, identifican quién está fallando en su tratamiento y por qué.

## 4.4 Diferenciadores frente a la competencia

| Diferenciador | Porvoz | Apps tradicionales (Medisafe, MyTherapy, etc.) |
|---------------|--------|------------------------------------------------|
| Canal principal | Llamada de voz | Notificación push |
| Requiere smartphone del paciente | No | Sí |
| Confirmación real de la toma | Sí, por voz | Marcada por el paciente en pantalla |
| Clasificación de respuestas con IA | Sí (Gemini) | No |
| Alertas al cuidador automáticas | Sí | Limitadas |
| Funciona para adultos mayores sin tecnología | Sí | No |

---

# 5. El Producto: Cómo Funciona

## 5.1 Flujo de uso (cuidador)

1. **Registro.** El cuidador crea su cuenta con email y contraseña. Confirma su correo.
2. **Configurar paciente.** Agrega al paciente con nombre, fecha de nacimiento, sexo, parentesco y número de teléfono.
3. **Agregar medicamentos.** Para cada paciente registra los medicamentos con: nombre, dosis, instrucciones (ej. "tomar con el desayuno"), horario, y máximo de reintentos si la llamada falla.
4. **Configurar notificaciones.** Decide qué tipo de eventos quiere recibir por email (confirmaciones, alertas, emergencias).
5. **El sistema toma el control.** A partir de ese momento, las llamadas se programan y ejecutan automáticamente.
6. **Revisar resultados.** En el dashboard ve estadísticas (cuántas llamadas se contestaron, cuántas alertas hay, cuál es la adherencia general). En el historial revisa caso por caso si quiere detalle.

## 5.2 Flujo de una llamada

Cuando llega la hora de un medicamento, el sistema:

1. Encola un trabajo en Celery para esa toma específica.
2. Le pide a Twilio que llame al número del paciente.
3. Twilio coloca la llamada. Si el paciente contesta, Twilio devuelve el control a Porvoz a través de un webhook.
4. Porvoz le habla al paciente: lo saluda por su nombre, le dice qué medicamento toca, le da las instrucciones que el cuidador escribió, y le pregunta si lo va a tomar.
5. El paciente responde hablando libremente. Porvoz graba lo que dijo, lo transcribe, y lo clasifica.

La clasificación tiene cuatro posibles resultados:

- **Confirmada.** El paciente dijo "sí", "ya lo tomé", "lo voy a tomar" o cualquier variación afirmativa. Se guarda como confirmada, fin.
- **Negativa.** El paciente dijo "no", "no lo voy a tomar". Se guarda, se programa un reintento si quedan disponibles, y se envía alerta al cuidador.
- **Aplazado.** El paciente dijo "después", "más tarde", "en un rato". Se programa un reintento en 10 minutos.
- **Emergencia.** El paciente dijo "me siento mal", "tengo dolor en el pecho", "no puedo respirar", o frases similares. Se dispara una alerta crítica al cuidador por correo, ignorando cualquier preferencia de notificación.

Si el paciente no contesta, Twilio lo reporta y Porvoz reprograma según el `max_reintentos` configurado en el medicamento.

## 5.3 Flujo para el paciente

Desde el lado del paciente todo es simple. Suena el teléfono, contesta, escucha el mensaje, responde hablando, cuelga. No hay app, no hay pantalla, no hay botones. Si la primera vez no entendió bien, el sistema repite la pregunta. Si el paciente se confunde y dice algo no relacionado, el sistema repregunta hasta 4 veces antes de cerrar la llamada.

## 5.4 Casos de uso reales

**Caso 1 — Adulto mayor con tres medicamentos al día.**
María, 78 años, vive con su hija. Toma losartán a las 8 AM, metformina a las 7 AM y atorvastatina a las 9 PM. La hija registra los tres medicamentos. María recibe tres llamadas al día. Confirma normalmente. La hija sólo recibe email cuando su mamá olvida una toma y la llamada termina sin confirmación tras los reintentos.

**Caso 2 — Cuidador profesional con varios pacientes.**
Un cuidador independiente que atiende 5 adultos mayores en sus casas, sin verlos durante el día. Usa el plan Profesional. Cada paciente tiene su programación. Recibe alertas centralizadas. Sólo se desplaza cuando hay algo crítico.

**Caso 3 — Emergencia detectada.**
Carlos, 71 años, contesta la llamada de su antihipertensivo. En lugar de confirmar, dice "me duele mucho el pecho". El sistema clasifica esto como emergencia y envía email inmediato a su hija, sin importar si tenía las notificaciones desactivadas. La hija lo llama, confirma la situación, llama a una ambulancia.

---

# 6. Modelo de Negocio

## 6.1 Estructura de planes

> **Aviso importante / Disclaimer financiero y operativo**
>
> Los valores, proyecciones, costos y márgenes presentados en esta sección fueron elaborados exclusivamente con fines académicos y de validación conceptual del modelo de negocio de Porvoz. Las cifras expuestas no constituyen una proyección financiera definitiva, una oferta comercial formal ni una garantía de rentabilidad, sostenibilidad operativa o viabilidad económica en un entorno real de mercado.
>
> Los cálculos fueron realizados con base en tarifas públicas y condiciones comerciales disponibles al momento del análisis, incluyendo referencias de proveedores externos como servicios de telefonía, infraestructura tecnológica y plataformas de comunicación. Sin embargo, dichos costos pueden variar significativamente debido a factores como cambios en las tarifas internacionales, fluctuaciones de la tasa de cambio COP/USD, impuestos, comisiones, políticas de los proveedores, consumo real de recursos, escalabilidad del sistema, comportamiento de los usuarios y condiciones regulatorias aplicables.
>
> En particular, los costos asociados a llamadas telefónicas, almacenamiento, procesamiento, infraestructura en la nube y automatización pueden incrementarse o reducirse dependiendo del volumen de uso, la duración promedio de las llamadas, la frecuencia de reintentos, la latencia de red, la expansión geográfica del servicio y futuras negociaciones comerciales con terceros proveedores.
>
> Asimismo, la estructura de precios propuesta para los planes Gratuito, Básico, Familiar y Profesional corresponde a una simulación estratégica diseñada para analizar escenarios de adopción, segmentación de usuarios y sostenibilidad preliminar del servicio. En caso de una implementación comercial real, se recomienda realizar un replanteamiento integral del modelo financiero y operativo, incluyendo estudios de mercado actualizados, validaciones de disposición de pago, análisis de competencia, costos legales, tributarios y regulatorios, así como pruebas piloto con usuarios reales.
>
> Las métricas presentadas deben interpretarse como aproximaciones de referencia y no como datos contables oficiales. Antes de cualquier despliegue productivo, inversión, comercialización o toma de decisiones empresariales, se recomienda complementar este análisis con asesoría financiera, jurídica y técnica especializada.


Porvoz tiene cuatro planes que cubren desde la prueba gratuita hasta el cuidado profesional. La diferencia entre planes está en la cantidad de pacientes que se pueden manejar, los medicamentos por paciente y la cantidad de llamadas mensuales.

| Plan | Descripción | Pacientes | Medicamentos | Llamadas/mes | Precio/mes (COP) |
|------|-------------|-----------|--------------|--------------|------------------|
| Gratuito | Prueba sin costo, para enganchar al usuario | 1 | 2 | 15 | 0 |
| Básico | Un paciente bajo control total | 1 | 5 | 90 | 24.900 |
| Familiar | Cuida a toda la familia desde un solo lugar | 4 | Sin límite | 300 | 59.900 |
| Profesional | Para cuidadores independientes y equipos de salud | 10 | Sin límite | 900 | 139.900 |

## 6.2 Costos y márgenes

Los costos están medidos contra tarifas reales de los proveedores, no estimados.

**Costo por llamada:** Twilio cobra $0.0377 USD/minuto a móviles colombianos (~158 COP/min). Con una duración promedio de 20 segundos y un colchón del 35% para reintentos y latencia, sale en **75 COP por llamada**.

**Costos fijos mensuales de operación: aproximadamente 279.600 COP/mes**, distribuidos en:

- Servidor AWS EC2: 63.000
- Base de datos en la nube: 63.000
- Almacenamiento de audios y registros: 8.400
- Dominio prorrateado: 4.200
- Número Twilio: 5.000
- Gemini API (colchón): 10.000
- GitHub Team (4 usuarios): 84.000
- Correos transaccionales: 42.000

## 6.3 Margen por plan

| Plan | Costo estimado (COP) | Precio (COP) | Margen por cliente |
|------|----------------------|--------------|--------------------|
| Gratuito | 1.200 | 0 | -1.200 |
| Básico | 7.200 | 24.900 | 17.700 |
| Familiar | 24.000 | 59.900 | 35.900 |
| Profesional | 72.000 | 139.900 | 67.900 |

## 6.4 Punto de equilibrio

Con 279.600 COP/mes en costos fijos, el punto de equilibrio se alcanza con:

- **16 clientes** en plan Básico, o
- **8 clientes** en plan Familiar, o
- **5 clientes** en plan Profesional, o
- una mezcla equivalente.

Un escenario realista de mes 6: 5 Básico + 3 Familiar + 1 Profesional ya genera un margen positivo de 63.400 COP/mes. El plan Gratuito no se cuenta en el cálculo: opera como canal de adquisición, no como fuente de ingreso.

## 6.5 Estrategia de monetización

**Freemium como punta de lanza.** El plan Gratuito permite probar Porvoz con un paciente y 15 llamadas al mes. Es suficiente para que un cuidador valide que la solución funciona, sin barrera de entrada.

**Códigos de acceso para promociones y alianzas.** El panel de administración permite generar códigos promocionales (`PROMO-XXXXXX-XXX`) con plan y duración configurables. Esto habilita:

- Convenios con centros geriátricos (códigos para todos sus residentes).
- Pruebas extendidas para influencers o referentes en cuidado de adultos mayores.
- Campañas de marketing con códigos limitados.

**Conversión natural por límite de capacidad.** Los planes están dimensionados para forzar la migración a un plan superior cuando el cuidador comienza a manejar más pacientes o necesita más llamadas. No es una restricción artificial: refleja costos reales.

**Pago manual en MVP.** En esta versión los pagos no están automatizados con pasarelas. El administrador registra cada pago en el panel y activa el plan manualmente. Esto es intencional para el MVP: simplifica el lanzamiento y permite ajustar precios sin fricción técnica.

---

# 7. Análisis de Mercado

## 7.1 Tamaño del mercado

Colombia tiene 5.7 millones de personas mayores de 65 años (DANE, 2023). Si se asume que el 30% maneja al menos un tratamiento crónico que requiere recordatorio (estimación conservadora), el mercado teórico es de 1.7 millones de personas. Si cada paciente tiene un cuidador con disposición a pagar, el mercado pagador potencial es de la misma magnitud.

Capturar el 0.1% de ese mercado (1.700 clientes) con un mix de planes Básico y Familiar generaría ingresos brutos de aproximadamente 60-80 millones COP/mes, suficiente para sostener un equipo dedicado.

## 7.2 Segmentos objetivo

**Cuidadores familiares directos.** Hijos o cónyuges que viven aparte del adulto mayor pero son responsables de su tratamiento. Segmento más grande y con mayor disposición emocional a pagar.

**Cuidadores profesionales independientes.** Personas que atienden múltiples adultos mayores por contrato privado. Necesitan eficiencia y trazabilidad.

**Centros geriátricos pequeños.** Instituciones que cuidan 5-30 adultos mayores. Reducir errores de medicación es valor directo.

**Clínicas ambulatorias con pacientes crónicos.** Hospitales que dan seguimiento a tratamientos en casa después de un alta. Aliado natural si se logra integración.

## 7.3 Competencia

| Tipo de competidor | Ejemplo | Por qué no compite directamente |
|--------------------|---------|---------------------------------|
| Apps de recordatorios | Medisafe, MyTherapy | Asumen smartphone y app activa en el paciente |
| Pastilleros físicos electrónicos | Hero, MedaCube | Caros, hardware-dependientes |
| Llamadas humanas (call centers de salud) | Servicios privados | Costo desproporcionado |
| Familiares haciendo el recordatorio manual | No aplica | Insostenible y propenso a fallos |

Porvoz se posiciona como la única opción que es: (a) por voz, (b) automatizada, (c) accesible en precio. El competidor real más cercano sería una alianza entre una farmacéutica y un proveedor de telefonía, lo cual aún no existe en Colombia.

## 7.4 Oportunidades de expansión

- **Otros mercados de habla hispana.** El producto es replicable en México, Argentina, Chile, Perú con cambios mínimos en idioma y proveedor de telefonía.
- **Integración con EPS o medicina prepagada.** Si se logra alianza, Porvoz se convierte en beneficio incluido en planes de salud para adultos mayores.
- **Productos derivados.** Llamadas para citas médicas, recordatorios de exámenes, seguimiento post-hospitalario.

---

# 8. Arquitectura Técnica

## 8.1 Stack tecnológico

| Capa | Tecnología | Versión | Por qué |
|------|------------|---------|---------|
| Lenguaje | Python | 3.13 | Madurez, librerías de IA, productividad |
| Framework web | Django | 5.2 | Robustez, batteries-included, ORM sólido |
| API | Django REST Framework | 3.16 | Para webhooks y endpoints estructurados |
| Servidor de aplicación | Gunicorn | 21 | Estándar Python en producción |
| Reverse proxy | Nginx | alpine | TLS, archivos estáticos, ruteo |
| Base de datos | PostgreSQL | 16 | Confiabilidad, JSONB para campos flexibles |
| Cache y cola | Redis | 7 | Cache + broker de Celery |
| Cola de tareas | Celery + django-celery-beat | 5 | Tareas asincrónicas y programadas |
| Proveedor de voz | Twilio Programmable Voice | API v9 | Cobertura, calidad, costo predecible |
| IA | Google Gemini | API actual | Clasificación de respuestas en español natural |
| Contenedores | Docker + Compose v2 | 24+ | Replicabilidad entre entornos |
| Hosting | AWS EC2 t3.medium | — | Costo bajo, control completo |
| CI/CD | GitHub Actions | — | Integración con repo, gratis para este uso |

## 8.2 Diagrama de componentes

```
                    HTTPS (Nginx, puerto 80/443)
                              │
                              ▼
                ┌──────────────────────────────┐
                │  Gunicorn (4 workers sync)   │   puerto 10000
                │     Django 5 / Python 3.13   │
                └──────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   Service layer       PostgreSQL 16           Redis 7
   (toda la lógica)     (datos)            (cache + cola)
        │
        ├──► Twilio (voz + webhooks)
        ├──► Google Gemini (IA)
        └──► Gmail SMTP (correos)

        ▲                                         ▲
        │                                         │
   Celery worker  ◄──── Redis broker ────►  Celery beat
   (envío de llamadas,                  (scheduler cada 60s)
    reintentos, emails)
```

## 8.3 Patrón de diseño

Toda la aplicación sigue un patrón estricto de tres capas:

- **Vistas (`views.py`)** sólo manejan HTTP: reciben la petición, validan permisos, delegan a un servicio, devuelven la respuesta. Cada vista tiene 30 líneas o menos.
- **Servicios (`services.py`)** contienen toda la lógica de negocio. Son funciones estáticas, fáciles de testear, sin dependencia de Django más allá de los modelos.
- **Modelos (`models.py`)** sólo definen estructura de datos y métodos de instancia simples. No tienen lógica de negocio compleja.

Esta separación hace que la mayoría de los tests sean tests de servicios, no de vistas. Eso da mejor cobertura con menos código.

## 8.4 Cómo se integran Twilio y Gemini

**Twilio.** Cuando Celery decide que toca llamar a un paciente, el `LlamadaService` le pide a Twilio que coloque la llamada. Twilio llama el número, y cuando el paciente contesta, hace un POST a un webhook nuestro (`/llamadas/webhook/voice/`). Ese webhook devuelve TwiML (un XML que le dice a Twilio qué decir). Cada respuesta del paciente genera otro POST a `/llamadas/webhook/gather/`. Al final, `/llamadas/webhook/status/` recibe el resultado y dispara las acciones derivadas (alertas, reintentos, registros).

**Gemini.** Cuando la respuesta del paciente no encaja en patrones obvios ("sí", "no", "después"), se envía la transcripción a Gemini con un prompt que le pide clasificar entre cuatro categorías: confirmada, negativa, aplazado, emergencia. Hay un filtro de seguridad previo: si la transcripción contiene palabras clave de emergencia ("me duele", "no puedo respirar", "ayuda"), se clasifica como emergencia sin llamar a Gemini, garantizando respuesta inmediata.

## 8.5 Escalabilidad

El diseño soporta crecimiento horizontal:

- Los workers de Celery se pueden multiplicar sin cambios de código.
- Postgres soporta cientos de conexiones concurrentes con la configuración por defecto.
- Redis maneja el broker y el cache; en escala mayor se separan en dos instancias.
- Gunicorn corre con 4 workers, se sube a 8 o 16 según carga.

La limitación más cercana sería Twilio: tiene rate limits por cuenta. Para volúmenes grandes se solicita aumento de cuota o se balancea entre números.

---

# 9. Desarrollo del Código

## 9.1 Organización del repositorio

```
proyecto-2/
├── docker/                  # Dockerfiles y configuración de Nginx
├── docker-compose.yml       # Stack de producción
├── docker-compose.dev.yml   # Overlay de desarrollo
├── porvoz/                  # Proyecto Django
│   ├── apps/                # Aplicaciones por dominio
│   ├── config/              # Settings, urls, health
│   ├── manage.py
│   └── requirements.txt
├── .github/workflows/       # CI/CD
├── scripts/                 # Utilidades (ngrok, etc.)
└── docs/                    # architecture.md, deployment.md
```

## 9.2 Apps de Django

| App | Capa | Responsabilidad |
|-----|------|-----------------|
| `core` | foundation | Modelo `Perfil`, enum de planes, context processor global |
| `shared` | utilidades | Parsing de teléfonos, decoradores de webhooks, excepciones |
| `autenticacion` | presentación | Registro, login, reset de contraseña |
| `usuarios` | presentación | Edición de perfil, límites de plan, preferencias de email |
| `dashboard` | presentación | Estadísticas y feed de actividad |
| `legal` | presentación | Términos, privacidad, notas de HIPAA/GDPR |
| `pacientes` | dominio | Pacientes y condiciones |
| `medicamentos` | dominio | Medicamentos, horarios, instrucciones |
| `notificaciones` | dominio | Notificaciones y envío transaccional |
| `llamadas` | dominio | Llamadas, integración Twilio, conversación Gemini |
| `admin_panel` | presentación | Códigos de acceso, planes, pagos, tickets de soporte |

Las dependencias fluyen en una dirección: `core ← shared ← dominio ← presentación`. Nada de presentación se importa desde dominio. Esto evita ciclos y facilita testear cada capa por separado.

## 9.3 Calidad del código

| Métrica | Resultado |
|---------|-----------|
| Tests automáticos | 142 pasando, 0 fallando |
| Tiempo de ejecución de la suite | ~75 segundos |
| Linter (ruff) | 0 errores |
| Vulnerabilidades críticas | 0 |
| Cobertura | ~80% (estimada en módulos críticos) |
| CI/CD | Verde en último build |

## 9.4 Pruebas automáticas

Las pruebas están distribuidas por app y cubren:

- Modelos: validación, métodos, propiedades calculadas.
- Servicios: happy path y casos de error.
- Vistas: control de acceso, redirecciones.
- Integraciones: webhooks de Twilio mockeados, clasificación de Gemini.

Ejemplos de pruebas:

- `test_aplicar_codigo_activa_plan` — verifica que un código de acceso válido active el plan correcto.
- `test_aplicar_codigo_expirado_por_fecha_limite` — verifica que un código vencido no se pueda redimir.
- `test_emergencia_dispara_alerta_critica` — verifica que la palabra "me siento mal" en una transcripción dispare alerta forzada.
- `test_max_reintentos_respetado` — verifica que el sistema no haga más reintentos de los configurados.

Las pruebas corren localmente con `python manage.py test` y en cada push a `main` o `development` vía GitHub Actions.

## 9.5 CI/CD

`.github/workflows/tests.yml` corre ruff y la suite completa en cada push/PR a `main` y `development`. Si algo falla, el merge queda bloqueado.

`.github/workflows/deploy.yml` además construye la imagen Docker para verificar que el Dockerfile sigue siendo válido. El despliegue actual es manual (`git pull && docker compose up -d` en el servidor); se puede automatizar más adelante.

---

# 10. Seguridad y Cumplimiento

## 10.1 Cumplimiento legal

Porvoz maneja información sensible de salud, lo que pone al producto en el alcance de regulaciones como **HIPAA** (estándar estadounidense de protección de datos médicos) y **GDPR** (regulación europea de privacidad). En Colombia aplica la **Ley 1581 de 2012** (Habeas Data) y los lineamientos del Ministerio de Salud sobre historia clínica.

Las medidas implementadas en el MVP:

- Política de privacidad y términos de uso visibles desde el footer (en `apps/legal/`).
- Consentimiento explícito al registrarse.
- Acceso a datos del paciente restringido al cuidador que lo registró.
- No se comparte información con terceros más allá de los proveedores de infraestructura necesarios (Twilio, Gemini), con quienes hay acuerdos de procesamiento de datos.

## 10.2 Seguridad técnica

**Validación de webhooks.** Todos los webhooks de Twilio se validan con el header `X-Twilio-Signature` para garantizar que la petición viene efectivamente de Twilio y no de un atacante. En producción, `TWILIO_VALIDATE_SIGNATURE=true`. Si la firma no coincide, la petición se rechaza con 403.

**Protección CSRF.** Todas las vistas no-API usan tokens CSRF de Django. Las APIs y webhooks tienen exenciones explícitas y controladas.

**Headers de seguridad.** Django impone por defecto:
- `X-Frame-Options: DENY` (previene clickjacking)
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: same-origin`
- `Cross-Origin-Opener-Policy: same-origin`

**Rate limiting.** Las rutas de autenticación (login, registro, reset de contraseña) están limitadas con `django-ratelimit` para mitigar ataques de fuerza bruta.

**Gestión de secretos.** Ninguna credencial está en el repositorio. Todas viven en `.env` en cada servidor, archivo que está excluido del control de versiones y del contexto de construcción de Docker.

**Auditoría con correlation-id.** Cada petición tiene un `X-Correlation-Id` único que se propaga en los logs (formato JSON), permitiendo trazar una petición de punta a punta entre el web, los workers y la base de datos.

**Healthcheck.** El endpoint `/api/health/` reporta el estado de la base de datos y Redis, usado por Docker para detectar problemas y por monitores externos para alertar.

**Sentry (opcional).** El sistema soporta integración con Sentry para captura de excepciones en producción. Se configura con `SENTRY_DSN`.

## 10.3 Gestión de contraseñas

Las contraseñas se almacenan con el algoritmo por defecto de Django (PBKDF2 con SHA256 + salt aleatorio). El proceso de reset funciona por enlace temporal enviado por email; el enlace expira en 24 horas. No se muestra al usuario si un email existe o no en la base de datos (mensaje genérico tanto si existe como si no), para evitar enumeración.

---

# 11. Despliegue e Infraestructura

## 11.1 Infraestructura actual

| Componente | Especificación |
|------------|----------------|
| Proveedor | AWS |
| Tipo de instancia | EC2 t3.medium |
| Sistema operativo | Ubuntu 24.04 LTS |
| Región | us-east-1 |
| IP pública | 34.198.74.65 |
| Orquestación | Docker Compose v2 |
| Disponibilidad esperada | 99.5% |

## 11.2 Servicios desplegados

`docker-compose.yml` levanta 6 servicios:

| Servicio | Imagen | Puerto | Función |
|----------|--------|--------|---------|
| db | postgres:16-alpine | interno 5432 | Base de datos |
| redis | redis:7-alpine | interno 6379 | Cache y broker |
| web | Dockerfile propio | 10000 | Aplicación Django (Gunicorn) |
| celery-worker | mismo image | — | Procesa tareas asincrónicas |
| celery-beat | mismo image | — | Scheduler (60 s tick) |
| nginx | nginx:alpine | 80/443 | Reverse proxy |

Hay un servicio opcional `flower` (puerto 5555) para monitoreo de Celery, detrás del profile `monitoring`.

## 11.3 Mantenibilidad

- Toda la configuración está en variables de entorno (`.env`).
- Las migraciones se aplican automáticamente al iniciar el contenedor.
- Los logs son estructurados (JSON) y revisables con `docker compose logs`.
- Los healthchecks detectan problemas antes de que afecten al usuario.
- Las imágenes son multi-etapa y corren con usuario no-root.

## 11.4 Operación

Los comandos más comunes:

```bash
# Estado de los contenedores
docker compose ps

# Logs en tiempo real
docker compose logs -f web

# Migraciones manuales (si es necesario fuera del arranque)
docker compose exec web python manage.py migrate

# Inicializar planes después de un reset
docker compose exec web python manage.py inicializar_planes

# Reiniciar sólo el web tras un cambio
docker compose restart web
```

## 11.5 Backups

Los volúmenes `postgres_data` y `media_files` son nombrados de Docker. Se pueden respaldar con `tar` y un contenedor temporal de Alpine. Se recomienda automatizar con cron y mover los respaldos a S3 o a otro host fuera de la instancia.

---

# 12. Historias de Usuario Entregadas

## 12.1 HUs del MVP de llamadas

| HU | Descripción | Estado |
|----|-------------|--------|
| HU-04 | Llamadas automáticas con IA | Completada |
| HU-05 | Registrar confirmación de toma | Completada |
| HU-07 | Validación y manejo de errores | Completada |
| HU-09 | Detectar respuestas negativas | Completada |
| HU-11 | Dashboard básico | Completada |
| HU-27 | Recuperar contraseña | Completada |
| HU-29 | Historial de llamadas | Completada |
| HU-30 | Notificaciones de emergencia | Completada |
| HU-31 | Sistema de acciones post-llamada | Completada |
| HU-32 | Integración de notificaciones con correo | Completada |
| HU-34 | Responsive en celular | Completada |

## 12.2 HUs del sprint final

| HU | Descripción | Estado |
|----|-------------|--------|
| HU-33 | Compliance y aspectos legales en salud | Completada |
| HU-40 | Modelo de negocio y estrategia de monetización | Completada |
| HU-43 | Métricas y analytics del producto | Completada |
| HU-44 | Ejecutar pruebas del sistema y reporte de errores | Completada |
| HU-45 | Despliegue y operación | Completada |
| HU-47 | Pruebas y medidas de seguridad e integridad | Completada |
| HU-50 | Panel de administración - gestión de pagos | Completada |
| HU-51 | Historial de transacciones | Completada |
| HU-52 | Códigos de acceso a planes | Completada |
| HU-56 | Métricas de empresa | Completada |

**Total entregado:** 21 historias de usuario completadas, todas con pruebas automatizadas asociadas.



---

# 13. Roadmap y Mejoras Futuras

Las siguientes mejoras quedaron identificadas durante el desarrollo y las pruebas de usabilidad, pero no entraron en el alcance del MVP. Se documentan aquí con justificación y prioridad sugerida para que el equipo que continúe pueda decidir su orden.

| Mejora | Justificación | Prioridad |
|--------|---------------|-----------|
| SMS como alternativa a email | Aumentar alcance de notificaciones | Baja |
| Login social (Google/Facebook) | Reducir fricción en registro | Baja |
| Mejora en diseño UX y UI | Mejor experiencia | Media |
| Confirmaciones por SMS del número agregado | Seguridad | Media |
| Twilio con número colombiano | Menor fricción para contestar la primera llamada (actualmente el número siempre es el mismo, por lo que basta agregarlo a contactos una sola vez) | Baja |
| App disponible en App Store y Android | Expansión de clientes | Media |

**Recomendación de orden:**

1. **Diseño UX y UI.** Es el cambio de mayor impacto perceptual para nuevos usuarios y respaldado por las pruebas de usabilidad.
2. **Confirmaciones por SMS del número agregado.** Mejora la seguridad y reduce errores en la captura del número del paciente.
3. **App disponible en stores.** Requiere mayor inversión pero abre canal de adquisición orgánico.
4. **SMS como alternativa a email, login social, número colombiano.** Mejoras incrementales que pueden entrar en sprints posteriores según feedback.


# 14. Equipo

El proyecto fue desarrollado por un equipo de cinco estudiantes de Ingeniería de Sistemas en EAFIT, durante el quinto semestre de la carrera. La organización del trabajo fue colaborativa, con responsabilidades distribuidas según las áreas de mayor interés y conocimiento de cada integrante.

**Integrantes:**

- Matías Martínez Moreno
- Julián Lara
- Luis Ramírez
- Samuel Samper
- Nathalia Cardoza


---

# 15. Cierre y Siguientes Pasos

## 15.1 Estado de la entrega

El producto está completo en su alcance de MVP, desplegado, probado y documentado. Los cinco entregables formales son:

1. **Código fuente** en el repositorio público de GitHub.
2. **Aplicación desplegada y accesible** en http://34.198.74.65.
3. **Documentación técnica** (encontrada en la wiki y carpetas docs del codigo).
4. **Documento general del proyecto** (este archivo).
5. **Documento privado con credenciales y detalles operativos + video de guia de uso** (entregado aparte).

## 15.2 Recomendación de continuidad

Si el Product Owner decide continuar con el producto, las acciones recomendadas en orden son:

1. **Validar con un piloto real.** Lanzar con grupos de cuidadores familiares, sin esperar a tener todas las mejoras. El feedback de uso real es más valioso que perfeccionar el producto en abstracto.
2. **Cerrar las mejoras de UX prioritarias** detectadas en pruebas de usabilidad.
3. **Habilitar TLS** (certificado SSL) en el dominio, idealmente con un nombre de dominio propio en lugar de la IP.
4. **Automatizar pagos** si los pilotos validan el modelo (integración con pasarela colombiana, ej. Wompi, ePayco, PayU).
5. **Configurar Sentry y un sistema de monitoreo** (UptimeRobot, Pingdom u otro) para alertar caídas.
6. **Programar backups automáticos** de Postgres a S3 con retención mínima de 30 días.

## 15.3 Limitaciones conocidas

Se documentan honestamente para que el equipo que continúe sepa con qué se encuentra:

- **TLS no configurado todavía.** La aplicación corre sobre HTTP. Aceptable para piloto en LAN, no recomendado para producción pública con datos sensibles.
- **Pagos manuales.** No hay integración con pasarela; el administrador registra cada pago.
- **Cobertura de pruebas estimada en 80%.** Buena, pero quedan flujos sin cubrir, especialmente en el panel administrativo.
- **Sin pruebas de carga formales.** El sistema debe aguantar varios cientos de usuarios concurrentes, pero no se ha probado en condiciones extremas.
- **Sin disaster recovery automatizado.** Los backups existen pero no hay un procedimiento documentado y probado de restauración.

---

# 16. Glosario y Referencias

## 16.1 Glosario

**Adherencia (a tratamiento).** Grado en que un paciente toma su medicación como fue prescrita.

**Cuidador.** Persona responsable de supervisar el tratamiento de un paciente; puede ser familiar, profesional independiente o personal de salud.

**Celery.** Sistema de colas de tareas en Python que permite ejecutar trabajos en segundo plano (en este caso, las llamadas programadas).

**Webhook.** Petición HTTP entrante a nuestro sistema, generalmente desde un servicio externo como Twilio, para informar de un evento o pedir una respuesta.

**TwiML.** Lenguaje de marcado de Twilio (XML) usado para indicarle a Twilio qué debe hacer durante una llamada (decir un texto, grabar audio, redirigir, etc.).

**HU (Historia de Usuario).** Unidad de trabajo del producto, expresada desde la perspectiva del usuario final.

**MVP (Minimum Viable Product).** Producto mínimo viable: la versión más simple del producto que entrega valor real y permite validar la hipótesis de negocio.

**HIPAA.** Health Insurance Portability and Accountability Act. Regulación estadounidense de protección de información médica.

**GDPR.** General Data Protection Regulation. Regulación europea de protección de datos personales.


---

**Fin del documento.**

Equipo Porvoz — 14 de Mayo de 2026
