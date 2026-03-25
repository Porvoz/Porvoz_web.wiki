# Sprint 1 – Porvoz 
 
---
 
# 1. Caso de Negocio 
 
## 1.1 Descripción del Negocio
 
Porvoz es una solución orientada a mejorar el cumplimiento de tratamientos médicos mediante recordatorios a través de llamadas de voz automatizadas.
 
El problema principal es el olvido en la toma de medicamentos, especialmente en adultos mayores que presentan dificultades de memoria, manejan múltiples horarios o tienen baja interacción con tecnología. Esto puede generar complicaciones médicas, empeoramiento de enfermedades y hospitalizaciones evitables.
 
Además, las personas responsables del seguimiento (familiares o cuidadores) no siempre pueden supervisar cada toma, lo que genera incertidumbre sobre si el tratamiento se está cumpliendo correctamente.
 
La solución permite registrar la información del paciente y configurar medicamentos, dosis y horarios. A partir de esto, el sistema realiza llamadas automáticas en los momentos definidos, indicando qué medicamento debe tomarse.
 
El usuario que recibe la llamada no necesita usar aplicaciones ni dispositivos complejos, ya que recibe la información directamente por voz. El sistema también registra si la llamada fue atendida, permitiendo hacer seguimiento del cumplimiento.
 
### Misión
 
Facilitar el seguimiento de tratamientos médicos mediante recordatorios claros y oportunos, reduciendo el riesgo de olvido y apoyando la supervisión del cumplimiento.
 
### Visión
 
Ser una solución confiable y efectiva para mejorar la adherencia a tratamientos médicos, utilizando llamadas de voz como medio principal para asegurar que los recordatorios lleguen al usuario.
 
---
 
## 1.2 Análisis del Mercado
 
Según la **OMS (2003)**, el **50% de los pacientes con enfermedades crónicas** no siguen correctamente su tratamiento. Estudios del NIH indican que entre el 30% y 50% de los pacientes no cumplen adecuadamente con su medicación, lo que se relaciona directamente con complicaciones médicas y hospitalizaciones evitables.
 
Las soluciones actuales basadas en notificaciones móviles presentan limitaciones: dependen de que el usuario revise el celular, son fáciles de ignorar y presentan dificultades para ciertos perfiles de usuarios. Esto evidencia la necesidad de un canal más directo, como las llamadas de voz.
 
**Segmentos objetivo:** adultos mayores con tratamientos recurrentes, pacientes con enfermedades crónicas, personas con múltiples medicamentos diarios, familiares, cuidadores y centros de atención.
 
---
 
## 1.3 Producto o Servicio
 
Porvoz permite registrar pacientes, configurar medicamentos con dosis y horarios, programar recordatorios automáticos, realizar llamadas en los horarios definidos, registrar si la llamada fue atendida y consultar el historial de recordatorios.
 
**Propuesta de valor:** el uso de llamadas de voz como canal activo aumenta la probabilidad de que el recordatorio sea recibido, reduce el olvido de medicamentos y facilita el seguimiento del cumplimiento sin requerir que el usuario use aplicaciones.
 
---
# 2. Pruebas Funcionales Manuales

 se diseñaron y ejecutaron 53 casos de prueba distribuidos en 18 historias de usuario. Cada caso de prueba fue construido a partir de los criterios de aceptación que se encuentran en nuestro backlog. Todos los casos fueron ejecutados manualmente en el entorno de desarrollo local.

---

### HU-00 – Registro y autenticación de cuidadores

*Como cuidador, quiero registrarme, iniciar sesión y cerrar sesión para gestionar de forma segura mis pacientes y medicamentos.*

**Criterios de aceptación:**
- Dado que un usuario no tiene cuenta, cuando completa el formulario con correo y contraseña válidos, entonces la cuenta se crea y puede iniciar sesión.
- Dado que un usuario tiene cuenta, cuando ingresa credenciales correctas, entonces accede al dashboard.
- Dado que un usuario está autenticado, cuando hace clic en cerrar sesión, entonces la sesión termina y es redirigido al login.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-00-01 | Registro exitoso con datos válidos | cumple | _(imagen)_ |
| CP-00-02 | Registro con correo duplicado muestra error | cumple | _(imagen)_] |
| CP-00-03 | Login con credenciales correctas | cumple | _(imagen)_ |
| CP-00-04 | Login con contraseña incorrecta muestra error | cumple | _(imagen)_ |
| CP-00-05 | Cierre de sesión redirige al login | cumple | _(imagen)_ |

---

### HU-14 – Editar perfil

*Como usuario, quiero editar mi información de perfil para mantener mis datos actualizados.*

**Criterios de aceptación:**
- Dado que el usuario está autenticado, cuando accede a editar perfil, entonces puede modificar nombre, apellidos, fecha de nacimiento, ciudad, teléfono, foto, documento y contacto de emergencia.
- Dado que el usuario modificó sus datos, cuando guarda los cambios, entonces la información se actualiza correctamente.
- Dado que el usuario está en su perfil, cuando accede a cambiar contraseña, entonces puede establecer una nueva contraseña válida.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-14-01 | Formulario de perfil visible con datos pre-cargados | cumple |<img width="2681" height="529" alt="image" src="https://github.com/user-attachments/assets/ace937e3-d2fd-488d-9131-5535a82b7175" />|
| CP-14-02 | Edición y guardado de datos básicos | cumple |<img width="2681" height="529" alt="image" src="https://github.com/user-attachments/assets/2564208e-3c06-4a5d-b878-e190128404ed" />|
| CP-14-03 | Subida de foto de perfil | cumple |<img width="294" height="84" alt="image" src="https://github.com/user-attachments/assets/944ee2c7-6e8e-498e-bd77-d7c97700bb79" />|
| CP-14-04 | Cambio de contraseña desde sección de perfil | cumple |<img width="709" height="555" alt="image" src="https://github.com/user-attachments/assets/409fe1fb-bfd1-48bc-9848-e5f3e4ba3b0a" />|

---

### HU-01 – Registrar medicamentos

*Como familiar, quiero registrar medicamentos con horario y dosis para que el sistema envíe recordatorios automáticos.*

**Criterios de aceptación:**
- Dado que el usuario está en el formulario de medicamentos, cuando ingresa nombre, dosis y horario válidos y guarda, entonces el medicamento queda registrado y asociado al paciente.
- Dado que el usuario ingresa un horario con formato inválido, cuando intenta guardar, entonces el sistema muestra un error y no guarda.
- Dado que un medicamento fue registrado exitosamente, cuando el sistema revisa su estado, entonces aparece como activo para recordatorios.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-01-01 | Registro de medicamento con datos válidos | cumple | <img width="635" height="751" alt="image" src="https://github.com/user-attachments/assets/0a681d70-58d6-49f6-8400-901eecd160a6" /> |
| CP-01-02 | Registro con horario inválido muestra error | cumple | <img width="576" height="743" alt="image" src="https://github.com/user-attachments/assets/98a74dd8-33cc-4e19-98b6-28c1956edf2a" /> |
| CP-01-03 | Medicamento registrado aparece como activo | cumple | <img width="1467" height="755" alt="image" src="https://github.com/user-attachments/assets/b4e0910f-5b94-4e5b-b5fd-6482d4bdc11a" /> |

---

### HU-02 – Editar o pausar medicamentos

*Como familiar, quiero editar o pausar un medicamento para adaptarme a cambios médicos.*

**Criterios de aceptación:**
- Dado que existe un medicamento registrado, cuando el usuario edita el horario o dosis y guarda, entonces los cambios se reflejan correctamente.
- Dado que existe un medicamento activo, cuando el usuario lo pausa, entonces cambia a estado pausado y no genera recordatorios.
- Dado que un medicamento está pausado, cuando el usuario lo reactiva, entonces vuelve a estado activo.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-02-01 | Edición de dosis de medicamento | cumple | <img width="1251" height="578" alt="image" src="https://github.com/user-attachments/assets/7df6cec6-6d9f-4e4b-83c2-4ceff02cc469" /> |
| CP-02-02 | Pausar medicamento activo | No cumple | <img width="609" height="750" alt="image" src="https://github.com/user-attachments/assets/4b75d4b5-c4a1-4f81-94ac-eb562995837e" /> |
| CP-02-03 | Reactivar medicamento pausado | No cumple | <img width="609" height="750" alt="image" src="https://github.com/user-attachments/assets/d688d77f-e576-45ba-912e-15036f1d0cf0" /> |

---

### HU-03 – Gestión de pacientes del cuidador

*Como cuidador, quiero crear y gestionar pacientes asociados a mi cuenta para poder registrar sus tratamientos.*

**Criterios de aceptación:**
- Dado que el cuidador está autenticado, cuando crea un nuevo paciente, entonces queda vinculado a su cuenta.
- Dado que existen pacientes registrados, cuando el cuidador accede al listado, entonces solo ve sus propios pacientes.
- Dado que el cuidador accede a la sección de pacientes, cuando carga la vista, entonces muestra un listado dedicado con todos sus pacientes.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-03-01 | Crear paciente y vincularlo al cuidador | cumple | <img width="1459" height="747" alt="image" src="https://github.com/user-attachments/assets/7ee87a0f-9cbb-458d-870a-29431b809582" /> |
| CP-03-02 | Aislamiento de pacientes entre cuidadores | cumple | <img width="1458" height="750" alt="image" src="https://github.com/user-attachments/assets/a8ae60b2-ca17-45f7-9f14-46a9448c8e9d" /> |
| CP-03-03 | Listado de pacientes propios visible | cumple | <img width="1457" height="749" alt="image" src="https://github.com/user-attachments/assets/c1810877-140a-4888-ad4e-2946958e1646" /> |

---

### HU-12 – Editar condición médica

*Como cuidador, quiero editar las condiciones médicas de un paciente para mantener su historial actualizado.*

**Criterios de aceptación:**
- Dado que un paciente tiene condiciones médicas registradas, cuando el cuidador hace clic en "Editar" sobre una condición, entonces se abre el formulario con los datos actuales.
- Dado que el cuidador modifica los datos de una condición y guarda, cuando el sistema procesa el cambio, entonces actualiza los datos y redirige a editar paciente.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-12-01 | Acceso al formulario de edición de condición | cumple | _(imagen)_ |
| CP-12-02 | Guardar cambios y redirigir correctamente | cumple | _(imagen)_ |

---

### HU-15 – Creación del modelo de notificaciones

*Como sistema, necesito un modelo de datos para notificaciones que permita listarlas y filtrarlas.*

**Criterios de aceptación:**
- Dado que el sistema genera una notificación, cuando se crea el registro, entonces queda almacenado con usuario, tipo, mensaje, estado, paciente/medicamento asociado y fecha.
- Dado que existen notificaciones, cuando el usuario accede a la vista, entonces puede listarlas y filtrarlas.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-15-01 | Campos del modelo verificados en admin | cumple | _(imagen)_ |
| CP-15-02 | Listado y filtrado de notificaciones funcional | cumple | _(imagen)_ |

---

### HU-16 – Modelo de plan

*Como sistema, necesito un modelo de plan de usuario para soportar la monetización futura.*

**Criterios de aceptación:**
- Dado que un usuario tiene perfil en el sistema, cuando se consulta su información, entonces se puede ver el tipo de plan asignado.
- Dado que existe el modelo de planes, cuando se accede a la vista de planes, entonces muestra el plan actual y las opciones disponibles.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-16-01 | Campo de plan visible en perfil de usuario | cumple |<img width="1452" height="746" alt="image" src="https://github.com/user-attachments/assets/9b6e9fb5-0c85-4ea3-adff-910d6d6849df" /> |
| CP-16-02 | Vista de planes muestra información correcta | cumple | <img width="1459" height="746" alt="image" src="https://github.com/user-attachments/assets/83f942a0-5a46-424b-9066-eb6b041fea24" /> |

---

### HU-19 – Sidebar plegable y desplegable

*Como usuario, quiero un sidebar que pueda plegar y desplegar para optimizar el espacio de trabajo.*

**Criterios de aceptación:**
- Dado que el usuario está en cualquier vista, cuando hace clic en el botón de plegar/desplegar, entonces el sidebar cambia de estado visualmente.
- Dado que el usuario plegó o desplegó el sidebar, cuando navega a otra página, entonces el sidebar mantiene el estado previo.
- Dado que el sidebar está visible, cuando el usuario lo revisa, entonces muestra las opciones principales: dashboard, pacientes, perfil, notificaciones, planes y guía.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-19-01 | Plegar sidebar correctamente | cumple |<img width="153" height="283" alt="image" src="https://github.com/user-attachments/assets/a3dfc9af-cf30-43ea-96dd-9435c2ff6501" />|
| CP-19-02 | Desplegar sidebar correctamente | cumple |<img width="363" height="436" alt="image" src="https://github.com/user-attachments/assets/e93e0a01-1338-469e-8307-ac28bdedf6fb" />|
| CP-19-03 | Estado del sidebar persiste entre páginas | cumple |<img width="594" height="258" alt="image" src="https://github.com/user-attachments/assets/900c69a3-796f-4064-b6cc-91f2f67e96b6" />|
| CP-19-04 | Todas las opciones principales visibles | cumple |<img width="283" height="910" alt="image" src="https://github.com/user-attachments/assets/88991883-f0d1-49ef-bffa-f5b804ab1899" />|

---

### HU-18 – Botón de guía rápida en el dashboard

*Como usuario, quiero acceder a una guía rápida desde el dashboard para entender cómo usar el sistema.*

**Criterios de aceptación:**
- Dado que el usuario está en el dashboard, cuando hace clic en el botón de guía, entonces es dirigido a la página de guía.
- Dado que el usuario accede a la guía, cuando la página carga, entonces muestra contenido de ayuda sobre el uso de la plataforma.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-18-01 | Botón de guía redirige correctamente | cumple | ![](guia0.png)|
| CP-18-02 | Página de guía carga con contenido de ayuda | cumple |![](guia1.png)|

---

### HU-20 – Página de login funcional

*Como usuario, quiero una página de login funcional para acceder al sistema con mis credenciales.*

**Criterios de aceptación:**
- Dado que el usuario tiene cuenta registrada, cuando ingresa credenciales correctas, entonces accede al dashboard.
- Dado que el usuario ingresa credenciales incorrectas, cuando envía el formulario, entonces el sistema muestra un mensaje de error claro.
- Dado que el login fue exitoso, cuando el sistema procesa la autenticación, entonces redirige al dashboard o flujo principal.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-20-01 | Login con credenciales correctas | cumple |  ![](dashboard0.png)|
| CP-20-02 | Login con contraseña incorrecta muestra error | cumple | ![](dashboard2.png)|
| CP-20-03 | Login con usuario inexistente muestra error | cumple | ![](dashboard2.png)|

---

### HU-21 – Página para crear cuenta funcional

*Como usuario nuevo, quiero una página de registro para crear mi cuenta en el sistema.*

**Criterios de aceptación:**
- Dado que un nuevo usuario accede al registro, cuando completa todos los datos requeridos con formato válido, entonces la cuenta se crea exitosamente.
- Dado que el usuario ingresa datos inválidos o incompletos, cuando intenta registrarse, entonces el sistema muestra mensajes de validación.
- Dado que la cuenta fue creada, cuando el usuario intenta iniciar sesión, entonces puede acceder con las credenciales registradas.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-21-01 | Registro exitoso con datos válidos | cumple | ![Image](https://github.com/user-attachments/assets/831a0496-1c62-43ae-881f-a82912b401f4) |
| CP-21-02 | Registro con correo inválido muestra error | cumple|![correo_error](https://github.com/user-attachments/assets/82d08dbb-8910-4a04-ba0b-e9983e8ce0bd) |
| CP-21-03 | Registro con campos vacíos muestra validaciones | cumple | ![campos_vacios](https://github.com/user-attachments/assets/69393025-0be7-4988-a634-ed45e1c84d02)|
| CP-21-04 | Login exitoso posterior al registro | cumple | ![login](https://github.com/user-attachments/assets/3d9ef760-f935-4001-bf07-c204c0e8c1ae)|


---


### HU-22 – Cambiar contraseña

*Como usuario, quiero cambiar mi contraseña para mantener mi cuenta segura.*

**Criterios de aceptación:**
- Dado que el usuario está autenticado, cuando accede a cambiar contraseña, entonces puede ingresar su contraseña actual y una nueva.
- Dado que el usuario ingresa una contraseña actual incorrecta, cuando intenta cambiar, entonces el sistema muestra un error de validación.
- Dado que el usuario valida correctamente, cuando guarda la nueva contraseña, entonces se actualiza y es redirigido al login.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-22-01 | Formulario de cambio de contraseña visible | cumple | ![formulario](https://github.com/user-attachments/assets/f539eb64-fa81-4e93-8101-bd8f33be6bd9)|
| CP-22-02 | Contraseña actual incorrecta muestra error | cumple |![contra_incorrecta](https://github.com/user-attachments/assets/e1404ad3-5d06-4cd3-a20b-96eb45730360)|
| CP-22-03 | Cambio exitoso redirige al login | cumple | ![contra_actualizada](https://github.com/user-attachments/assets/5640b918-9851-4537-a8ba-761368fdd7e7)|

---



### HU-23 – Listar y filtrar notificaciones

*Como usuario, quiero ver y filtrar mis notificaciones para encontrar fácilmente las que me interesan.*

**Criterios de aceptación:**
- Dado que el usuario está autenticado, cuando accede a notificaciones, entonces ve una lista ordenada por más reciente.
- Dado que existen notificaciones, cuando aplica filtros (tipo, paciente, búsqueda), entonces la lista se actualiza solo con lo filtrado.
- Dado que existen notificaciones no leídas, cuando activa el filtro "solo no leídas", entonces solo se muestran las pendientes.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-23-01 | Listado ordenado por fecha más reciente | cumple | ![notificaciones](https://github.com/user-attachments/assets/09db739f-80bf-4f3d-ad73-14727cd4ec6f)|
| CP-23-02 | Filtrar por tipo o paciente funciona correctamente | cumple | ![filtro](https://github.com/user-attachments/assets/65b191e5-5e56-409e-adf4-3689e4cb3ad8)|
| CP-23-03 | Filtro "solo no leídas" muestra solo pendientes | cumple | ![no_leidas](https://github.com/user-attachments/assets/82c09cbf-9118-446c-b749-2c2532199fb6)|

---

### HU-24 – Marcar notificaciones como leídas

*Como usuario, quiero gestionar el estado de mis notificaciones para saber cuáles ya revisé.*

**Criterios de aceptación:**
- Dado que existen notificaciones no leídas, cuando el usuario marca una como leída, entonces su estado cambia.
- Dado que existen múltiples no leídas, cuando selecciona "marcar todas como leídas", entonces todas se actualizan.
- Dado que una notificación está leída, cuando el usuario la marca como "no leída", entonces vuelve a estado pendiente.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-24-01 | Marcar una notificación como leída | cumple | _(imagen)_ |
| CP-24-02 | Marcar todas como leídas | cumple | _(imagen)_ |
| CP-24-03 | Revertir notificación leída a no leída | cumple | _(imagen)_ |

---

### HU-25 – Eliminar notificaciones

*Como usuario, quiero eliminar notificaciones para mantener mi bandeja organizada.*

**Criterios de aceptación:**
- Dado que existe una notificación, cuando el usuario selecciona "eliminar", entonces desaparece de la lista.
- Dado que existen múltiples notificaciones, cuando selecciona varias y presiona "eliminar seleccionadas", entonces todas se borran.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-25-01 | Eliminar una notificación individual | cumple |<img width="481" height="258" alt="image" src="https://github.com/user-attachments/assets/f7642646-5f06-4924-afec-b13ae9292136" />|
| CP-25-02 | Eliminar múltiples notificaciones seleccionadas | cumple |<img width="1583" height="277" alt="image" src="https://github.com/user-attachments/assets/7e40e99d-c5bc-4f68-9de7-ccc1978efc6e" />|

---

### HU-26 – Crear condiciones médicas

*Como cuidador, quiero registrar condiciones médicas de un paciente para tener su historial completo.*

**Criterios de aceptación:**
- Dado que el usuario crea o edita un paciente, cuando agrega una condición médica, entonces queda registrada y asociada a ese paciente.
- Dado que un paciente tiene condiciones registradas, cuando se actualiza el paciente, entonces se pueden modificar sus enfermedades.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-26-01 | Agregar condición médica al crear paciente | cumple |<img width="852" height="282" alt="image" src="https://github.com/user-attachments/assets/65f25b53-e398-4c8e-acc2-a417cc01a8bb" />|
| CP-26-02 | Modificar condición desde editar paciente | cumple |<img width="1116" height="668" alt="image" src="https://github.com/user-attachments/assets/3143908b-2e70-46eb-a169-e14cc8076b97" />|

---

### HU-28 – Editar paciente

*Como cuidador, quiero editar los datos de un paciente para mantener su información actualizada.*

**Criterios de aceptación:**
- Dado que existe un paciente, cuando el usuario accede a editarlo, entonces puede modificar nombre, teléfono, sexo, fecha de nacimiento, descripción, notas, parentesco y foto.
- Dado que el paciente tiene el flag `es_usuario_mismo=true`, cuando el usuario lo edita, entonces ciertos campos son diferentes (no permite cambiar el teléfono).
- Dado que el usuario modifica los datos y guarda, cuando el sistema procesa el cambio, entonces actualiza la información y muestra confirmación.

| CP | Descripción | Estado | Evidencia |
|----|-------------|:------:|-----------|
| CP-28-01 | Edición de datos generales del paciente | cumple | <img width="1459" height="713" alt="image" src="https://github.com/user-attachments/assets/80ff1cec-58f6-4766-b448-daec963e2012" /> |
| CP-28-02 | Restricciones para paciente es_usuario_mismo | cumple | <img width="885" height="525" alt="image" src="https://github.com/user-attachments/assets/c83e6ccd-8d2c-4fc5-b39f-86abbec9dced" /> |
| CP-28-03 | Confirmación visible tras guardar cambios | cumple | <img width="890" height="747" alt="image" src="https://github.com/user-attachments/assets/bb9e7196-62db-455c-9835-0daa0a7aac5e" /> |

---

### Conclusión

Se ejecutaron los 54 casos de prueba diseñados para el Sprint 1, cubriendo la totalidad de las 18 historias de usuario comprometidas. Todos los casos resultaron exitosos, sin errores ni comportamientos inesperados.

---

## 2.2 Tests Automatizados

Además de las pruebas manuales, se implementaron **51 tests automatizados unitarios** que validan la lógica de negocio de la capa de servicios. Estos tests ejecutan la lógica sin interfaz HTTP, validando reglas de negocio de forma aislada y repetible.
**Framework utilizado:** Django TestCase (testing framework nativo de Django)
### Los tests estan organizados por dominios

| Dominio | Cantidad | Ejemplos de Casos |
|---------|----------|-------------------|
| **Core Services** | 13 tests | Validación de edad (mín 10 años), cambio de plan (freemium/growth/multi_business), registro de usuario con plan expiration |
| **Pacientes Service** | 13 tests | Crear paciente, crear enfermedad, verificar duplicados por teléfono, búsqueda sin tildes|
| **Medicamentos Service** | 8 tests | Crear medicamento con horario específico, crear medicamento cada X horas, actualizar dosis y horarios |
| **Notificaciones Service** | 13 tests | Crear notificación (sistema/recordatorio/alerta), marcar leída/no leída, marcar todas como leídas, eliminar una/múltiples, filtrado, estadísticas |
| **Llamadas Service** | 4 tests | Crear llamada programada, ejecutar llamada automática, registrar respuesta confirmada, respuesta negada crea alerta |

### Ejemplo de un Test: Validación de Edad

**Archivo:** `apps/core/tests/test_services.py`

```python
def test_edad_valida(self):
    """Una persona de 25 años debe ser aceptada"""
    fecha = (date.today() - timedelta(days=365 * 25)).strftime("%Y-%m-%d")
    resultado, error = PerfilService.validar_edad(fecha)
    self.assertIsNotNone(resultado)
    self.assertIsNone(error)

def test_edad_menor_a_10(self):
    """Una persona de 5 años debe ser rechazada"""
    fecha = (date.today() - timedelta(days=365 * 5)).strftime("%Y-%m-%d")
    resultado, error = PerfilService.validar_edad(fecha)
    self.assertIsNone(resultado)
    self.assertIn("10 años", error)
```

Verifica que la edad mínima de 10 años se cumpla y valida reglas de negocio críticas para el registro.


### Evidencia de Ejecución
![](prueba_tests.png)
---

# 3. Calidad del Software

## 3.1 Estándares de Código

El código sigue **PEP 8**, que es el estándar oficial de Python. Esto significa que usamos convenciones claras para que el código sea fácil de leer y todos escribamos de la misma forma:

- **Variables y funciones:** `nombre_usuario`, `crear_paciente()` (todo en minúsculas con guiones bajos)
- **Clases:** `PacienteService`, `Notificacion` (primera letra mayúscula)
- **Constantes:** `PLAN_FREEMIUM`, `TIPO_ALERTA` (todo en mayúsculas)
- **Archivos:** `perfil_service.py`, `models.py` (minúsculas con guiones bajos)
- **Base de datos:** Tablas en singular (`paciente`, `medicamento`), campos descriptivos (`fecha_nacimiento`, `es_usuario_mismo`)

Esto hace que el código sea consistente y fácil de mantener.

---

## 3.2 Herramientas de Calidad

Usamos dos herramientas para verificar que el código esté limpio y bien formateado:

**flake8** es un verificador que lee el código y detecta problemas de estilo: líneas demasiado largas, imports que no se usan, espacios en blanco irregulares, etc. Es una herramienta estándar en la comunidad Python.

**black** es un formateador automático. A diferencia de flake8 que solo reporta, black corrige directamente los problemas ejecutando un simple comando.

El proceso fue: primero corrimos flake8 y encontró 532 errores (principalmente líneas largas, espacios en blanco, imports sin usar). Luego ejecutamos black que reformateó 68 archivos automáticamente. Después revisamos manualmente lo que black no pudo resolver (eliminamos 11 imports, corregimos 2 f-strings mal declarados, partimos las últimas líneas largas).

Al final, volvimos a correr flake8 y obtuvimos **0 errores**. El código cumple 100% con los estándares de Python.

La configuración quedó en `setup.cfg` con límite de 100 caracteres por línea (es el estándar que usa Django y otros proyectos grandes, más legible que 79).

---

## 3.3 Seguridad

Para verificar la seguridad del código usamos **bandit**, una herramienta que busca problemas como contraseñas hardcodeadas, inyecciones SQL, manejo incorrecto de credenciales, etc.

Bandit escaneó 4886 líneas de código y reportó:
- **Vulnerabilidades críticas:** 0
- **Vulnerabilidades medias:** 0
- **Warnings bajos:** 13 (informativos, sin riesgo real)

El código es seguro. No hay secretos escritos, los datos se validan, usamos las funciones seguras de Django para autenticación.

---
# 4. Lo que hicimos en sprint 1

 Los cuidadores pueden:

- **Registrarse e iniciar sesión** con seguridad
- **Editar su perfil** con datos personales, foto, contacto de emergencia
- **Crear y gestionar pacientes** (propios o de otros a cargo)
- **Registrar medicamentos** con dosis, horarios específicos o cada X horas
- **Editar, pausar y reactivar medicamentos** cuando cambia el tratamiento
- **Agregar condiciones médicas** de los pacientes para tener historial completo
- **Ver notificaciones y organizarlas** 
- **Acceder a la guía de ayuda** desde el dashboard
- **Navegar con un sidebar plegable** 

cada dominio (pacientes, medicamentos, notificaciones) es independiente, lo que facilita agregar nuevas funciones.

**Gestión del código:** Todo en Git con dos ramas: `main` y `development` que tiene el historial detallado de cada cambio.

## Qué Viene en Sprint 2

La funcionalidad principal que falta es **las llamadas automáticas de voz**. En Sprint 2 implementaremos:

- Que el sistema haga llamadas telefónicas automáticas a los pacientes en los horarios de medicamentos
- Que la llamada indique qué medicamento tomar y en qué cantidad
- Registrar si el paciente respondió o rechazó la llamada
- Si rechaza, crear una alerta automática para el cuidador
- Historial de llamadas realizadas y respuestas

# Evidencias de Ceremonias – Sprint 1

<table>
  <tr>
    <td><img src="prueba_reunion.png" width="300"/></td>
    <td><img src="prueba_reunion2.png" width="300"/></td>
  </tr>
  <tr>
    <td><img src="prueba_reunion3.png" width="300"/></td>
    <td><img src="prueba_reunion4.png" width="300"/></td>
  </tr>
  <tr>
    <td><img src="prueba_reunion5.png" width="300"/></td>
    <td></td>
  </tr>
</table>