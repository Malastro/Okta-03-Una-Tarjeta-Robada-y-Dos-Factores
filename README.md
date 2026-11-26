# Okta 03 — Una tarjeta robada, dos factores y un mayorista cabreado

| Ficha técnica | Detalle |
|---|---|
| Plataforma | Okta Identity Engine |
| Entorno | Okta Integrator Free Plan |
| Área IAM | Authentication & Access Management |
| Tecnologías | MFA, FIDO2 WebAuthn, Windows Hello, SAML 2.0 |
| Controles | Global Session Policy, App Sign-in Policy, Default Deny |
| Auditoría | Okta System Log |
| Fecha de realización | 26 de noviembre de 2026 |
| Estado | Completado y verificado |

## 1. Descripción del proyecto

Este laboratorio está inspirado en el episodio 1x06 de *La que se avecina*: **«Un voyeur, una inspección y una tarjeta de crédito»**.

Antonio Recio, mayorista de pescado congelado y propietario de Mariscos Recio, descubre que ha perdido su cartera. Cuando su tarjeta de crédito empieza a utilizarse para realizar compras que él no ha autorizado, decide investigar quién está detrás de los cargos en lugar de cancelarla inmediatamente.

La situación termina complicándose cuando varios vecinos de Mirador de Montepinar descubren que pueden aprovecharse de la tarjeta. Una vez más, la desconfianza de Antonio hacia sus vecinos parece estar bastante justificada.

Trasladamos este incidente al entorno digital de **Mirador de Montepinar S. L.**, donde Antonio utiliza Okta para acceder a las herramientas empresariales de Mariscos Recio.

Preocupado por la posibilidad de que alguien consiga sus credenciales y acceda a información del negocio, Antonio solicita a Enrique Pastor que refuerce la seguridad de sus aplicaciones. Sin embargo, no quiere que los nuevos requisitos de autenticación afecten innecesariamente al resto de los vecinos.

Enrique propone establecer un modelo de autenticación que combine dos niveles de protección:

- **Autenticación multifactor (MFA)** para acceder a la organización de Okta mediante contraseña y un segundo factor.
- **Autenticación resistente al phishing** para acceder a una aplicación empresarial sensible, utilizando una passkey basada en FIDO2 WebAuthn.

El objetivo del laboratorio es implementar y verificar estos controles mediante **Global Session Policies y App Sign-in Policies**, comprobando cómo Okta aplica requisitos diferentes según el recurso al que intenta acceder el usuario.

Para representar la aplicación protegida, se creará una integración SAML 2.0 denominada `Mariscos Recio - Portal de Pedidos`, utilizando IAMShowcase como Service Provider de pruebas.

A través de Antonio Recio se comprobará el acceso autorizado con MFA y passkey. Javier Maroto participará en una prueba negativa: tendrá asignada temporalmente la aplicación, pero no pertenecerá al grupo autorizado para acceder a ella.

El laboratorio también permitirá distinguir los errores de autenticación de las denegaciones provocadas por políticas de acceso, utilizando **System Log** para investigar y verificar los resultados.

Las pruebas incluirán el registro de una passkey mediante Windows Hello, la comprobación de la federación SAML, la reautenticación con una sesión global activa y la aplicación de una regla de denegación por defecto (*default deny*).

Se trabajarán conceptos fundamentales de *Identity and Access Management (IAM)* como autenticación multifactor, resistencia al phishing, políticas de acceso, federación de identidades y separación entre autenticación y autorización.

**Escenario ficticio:** Mirador de Montepinar S. L., donde Antonio Recio ha descubierto que proteger una cuenta con una contraseña puede ser tan mala idea como dejar la tarjeta de crédito en manos de sus vecinos. Esta vez, al menos, Enrique Pastor tiene una solución que no requiere convocar una junta extraordinaria.

## 2. Objetivos técnicos

El objetivo de este laboratorio es implementar y verificar un modelo de autenticación reforzada en Okta para proteger el acceso a las aplicaciones de Mariscos Recio, combinando autenticación multifactor convencional con mecanismos resistentes al phishing.

Para ello, se establecen los siguientes objetivos:

1. **Configurar una Global Session Policy:** crear una política específica para `Mariscos Recio` que exija contraseña y autenticación multifactor al establecer una sesión en Okta.

2. **Implementar una App Sign-in Policy:** definir requisitos de autenticación específicos para una aplicación empresarial, independientemente de que el usuario ya tenga una sesión global activa.

3. **Exigir autenticación resistente al phishing:** configurar una regla que requiera dos tipos de factores y un autenticador compatible con FIDO2 WebAuthn u Okta Verify FastPass.

4. **Registrar y utilizar una passkey:** configurar una clave de acceso mediante Windows Hello y comprobar su funcionamiento durante la autenticación.

5. **Implementar una integración SAML 2.0:** conectar Okta con un Service Provider de pruebas y verificar que la federación se completa correctamente.

6. **Aplicar una política de denegación por defecto:** configurar una Catch-all Rule que bloquee las solicitudes que no cumplan las condiciones de la regla principal.

7. **Validar accesos permitidos y denegados:** comprobar que Antonio Recio puede acceder al Portal de Pedidos mientras que Javier Maroto recibe una denegación, aunque tenga temporalmente asignada la aplicación.

8. **Auditar las operaciones:** utilizar System Log para identificar evaluaciones de políticas, verificaciones de identidad, registros de autenticadores y resultados de acceso.

También se investigará una incidencia de autenticación provocada por credenciales incorrectas, diferenciando ese problema de una denegación de acceso causada por una política.

## 3. Entorno y tecnologías utilizadas

El laboratorio se desarrolló en un entorno **Okta Integrator Free Plan**, reutilizando identidades y configuraciones de los laboratorios anteriores.

Se utilizaron dos cuentas de prueba para validar comportamientos distintos: Antonio Recio como usuario autorizado y Javier Maroto como usuario externo al grupo protegido.

### 3.1. Tecnologías y funcionalidades

| Tecnología | Aplicación en el laboratorio |
|---|---|
| Okta Identity Cloud | Plataforma central de autenticación y gestión de acceso. |
| Universal Directory | Administración de las identidades de prueba. |
| Okta Groups | Delimitación del personal autorizado de Mariscos Recio. |
| Authenticator Enrollment Policies | Revisión de los requisitos existentes de inscripción de autenticadores. |
| Global Session Policies | Exigencia de contraseña y MFA para establecer una sesión en Okta. |
| App Sign-in Policies | Aplicación de requisitos de autenticación específicos al Portal de Pedidos. |
| Okta Verify | Segundo factor utilizado durante las pruebas de MFA convencional. |
| Passkey / FIDO2 WebAuthn | Autenticación resistente al phishing mediante Windows Hello. |
| SAML 2.0 | Federación entre Okta y el Service Provider de pruebas. |
| IAMShowcase | Recepción de respuestas SAML y validación del flujo de federación. |
| System Log | Investigación de eventos de autenticación, evaluación de políticas y autorización. |

### 3.2. Identidades utilizadas

| Usuario | Función |
|---|---|
| Antonio Recio | Usuario autorizado para acceder al Portal de Pedidos. |
| Javier Maroto | Usuario de control utilizado para verificar la denegación de acceso. |
| Super Administrator | Configuración de políticas, integración SAML y revisión de eventos. |

Antonio ya disponía de contraseña, Okta Verify registrado en un iPhone y correo electrónico como métodos de seguridad.

La passkey se registró durante el laboratorio mediante Windows Hello en un dispositivo Windows 11.

Javier se utilizó exclusivamente para comprobar el comportamiento de la política ante un usuario que no pertenecía al grupo autorizado.

### 3.3. Grupos y políticas existentes

Antes de modificar el entorno, se revisaron las pertenencias de Antonio Recio.

| Grupo | Pertenencia |
|---|---|
| `Everyone` | Automática |
| `Slack` | Gestionada mediante Group Rule |
| `Junta` | Manual |
| `Mariscos Recio` | Manual |

El grupo `Mariscos Recio` se creó específicamente para este laboratorio y se incorporó a Antonio como único miembro.

También se identificaron las siguientes políticas existentes:

| Política | Tipo | Ámbito |
|---|---|---|
| `RH-Enrollment` | Authenticator Enrollment Policy | `GRP-RH` |
| `Junta` | Authenticator Enrollment Policy | `Junta` |
| `Policy-RH` | Global Session Policy | `GRP-RH` |
| `Default Policy` | Global Session Policy | `Everyone` |

Estas configuraciones se conservaron para evitar interferencias con otros laboratorios.

La Default Policy permitía establecer sesiones sin exigir MFA específicamente desde esa política. Este comportamiento sirvió como referencia para crear un requisito adicional para Mariscos Recio.

### 3.4. Global Session Policy

Se creó la política:

**`MFA Mariscos Recio`**

Asignada exclusivamente al grupo `Mariscos Recio`.

Su regla principal quedó configurada de la siguiente manera:

| Parámetro | Configuración |
|---|---|
| Rule name | `Mariscos Recio - MFA` |
| Grupo asociado a la política | `Mariscos Recio` |
| Access | Allowed |
| Establish the user session with | A password |
| Multifactor authentication | Required |
| Maximum global session lifetime | 1 day |
| Maximum global session idle time | 2 hours |
| Session cookies persist across browser sessions | Disabled |
| Users will be prompted for MFA | At every sign in |

La política se situó por encima de `Default Policy`.

Durante las pruebas, Antonio tuvo que autenticarse mediante contraseña y Okta Verify para establecer su sesión.

### 3.5. Aplicación SAML 2.0

Para comprobar el acceso a una aplicación protegida, se creó la integración:

**`Mariscos Recio - Portal de Pedidos`**

Se utilizó IAMShowcase como Service Provider de demostración.

| Parámetro | Configuración |
|---|---|
| Sign-in method | SAML 2.0 |
| Single sign-on URL | `https://sptest.iamshowcase.com/acs` |
| Audience URI (SP Entity ID) | `IAMShowcase` |
| Name ID format | Unspecified |
| Application username | Okta username |
| Default RelayState | Vacío |
| Certificado de firma activo | Activo |
| Grupo asignado | `Mariscos Recio` |
| SSO flow | IdP-initiated SSO |

IAMShowcase se utilizó exclusivamente para probar el flujo de federación SAML.

El nombre `Mariscos Recio - Portal de Pedidos` representa una aplicación ficticia del escenario. No se desarrolló un portal empresarial propio.

La prueba se consideró completada cuando el Service Provider mostró el mensaje de federación correcta e identificó a Antonio mediante su `NameID`.

### 3.6. App Sign-in Policy

Se creó una política de autenticación independiente:

**`Acceso seguro Mariscos Recio`**

La política se asoció exclusivamente a la aplicación `Mariscos Recio - Portal de Pedidos`.

Su configuración final quedó definida mediante dos reglas.

**Regla 1: Acceso resistente al phishing**

| Parámetro | Configuración |
|---|---|
| Priority | 1 |
| User's group membership includes | `Mariscos Recio` |
| Access | Allowed after successful authentication |
| User must authenticate with | Any 2 factor types |
| Possession factor constraints | Phishing resistant |
| Require user interaction | Enabled |
| Authentication methods | Allow any method that can meet the requirements |
| Prompt for authentication | Every time user signs in to resource |

La regla permite el acceso a los miembros de `Mariscos Recio` que satisfacen los requisitos de autenticación.

**Regla 2: Catch-all Rule**

| Parámetro | Configuración |
|---|---|
| Priority | 2 |
| Condition | Any request |
| Access | Denied |

La Catch-all Rule se configuró para denegar las solicitudes que no coincidieran con la regla prioritaria.

Esta configuración aplica el principio de *default deny*: las solicitudes deben cumplir expresamente las condiciones de acceso permitidas.

### 3.7. Arquitectura de autenticación

El laboratorio utiliza dos niveles de protección.

**Primer nivel: sesión global de Okta**

Antonio accede a Okta mediante contraseña y Okta Verify, cumpliendo los requisitos de `MFA Mariscos Recio`.

**Segundo nivel: acceso a la aplicación**

Cuando Antonio selecciona el Portal de Pedidos, Okta evalúa `Acceso seguro Mariscos Recio`.

La regla exige un autenticador resistente al phishing. Durante el laboratorio, Antonio registró una passkey mediante Windows Hello y completó posteriormente el acceso federado.

En cambio, Javier Maroto pudo iniciar sesión en Okta y visualizar la aplicación mientras estuvo asignada temporalmente, pero recibió una denegación al intentar acceder al Portal de Pedidos.

System Log confirmó que la denegación procedía de la Catch-all Rule.

Este diseño permitió comprobar que **una sesión global válida y una aplicación asignada no garantizan por sí solas que el usuario pueda superar los controles de autenticación específicos del recurso**.

## 4. Desarrollo del laboratorio

### 4.1. Preparación de las identidades y revisión de seguridad

Tras el incidente de la tarjeta de crédito, Antonio Recio decide reforzar la seguridad de las aplicaciones de Mariscos Recio. Enrique Pastor propone implementar autenticación multifactor y establecer requisitos adicionales para acceder a las herramientas que contienen información del negocio.

Antes de realizar cambios, se revisaron las configuraciones existentes en el entorno de Okta para evitar conflictos con las políticas de otros laboratorios.

Desde **Security → Authenticators → Setup**, se comprobó que estaban activos los siguientes autenticadores:

| Autenticador | Tipo de factor | Estado |
|---|---|---|
| Password | Knowledge | Active |
| Email | Possession | Active |
| Okta Verify | Possession, con capacidades adicionales según el método | Active |
| Passkey (FIDO2 WebAuthn) | Possession, con capacidades adicionales según la verificación | Active |

También se revisaron las Authenticator Enrollment Policies existentes, especialmente las asociadas a los grupos `GRP-RH` y `Junta`.

Se decidió conservar estas políticas sin modificaciones.

A continuación, desde **Directory → Groups**, se creó el grupo:

**`Mariscos Recio`**

Se incorporó a Antonio Recio como único miembro.

Al revisar su perfil, se confirmó que Antonio estaba activo y pertenecía a `Everyone`, `Slack`, `Junta` y `Mariscos Recio`.

Desde la configuración de seguridad de su cuenta también se comprobó que ya tenía registrados una contraseña, Okta Verify en un iPhone y correo electrónico. Todavía no disponía de una passkey.

Esta revisión permitió establecer las condiciones iniciales de la prueba sin eliminar autenticadores ni modificar las pertenencias existentes.

### 4.2. Configuración de la Global Session Policy

El siguiente paso consistió en revisar los requisitos de autenticación utilizados para establecer sesiones en Okta.

Desde **Security → Global Session Policy** se identificaron dos políticas existentes:

- `Policy-RH`, asignada a `GRP-RH`.
- `Default Policy`, asignada a `Everyone`.

La regla activa de `Default Policy` tenía configurado `MFA: Not Required`.

Como Antonio no pertenecía a `GRP-RH`, se decidió crear una política específica para Mariscos Recio.

**Política creada:** `MFA Mariscos Recio`

**Grupo asignado:** `Mariscos Recio`

Dentro de la política se configuró la regla `Mariscos Recio - MFA` con los siguientes parámetros:

| Parámetro | Configuración |
|---|---|
| Access | Allowed |
| Establish the user session with | A password |
| Multifactor authentication | Required |
| Maximum Okta global session lifetime | 1 day |
| Maximum idle time | 2 hours |
| Session cookies persist across browser sessions | Disabled |
| Users will be prompted for MFA | At every sign in |

La política se situó por encima de `Default Policy`, de manera que los miembros de Mariscos Recio recibieran los requisitos específicos de autenticación.

No se modificaron las políticas existentes de Recursos Humanos ni de la Junta.

### 4.3. Primera prueba: autenticación multifactor de Antonio

Una vez creada la política, se inició sesión como Antonio Recio desde una ventana de incógnito, sin reutilizar una sesión anterior.

El proceso exigió primero la contraseña y posteriormente una verificación mediante Okta Verify.

Antonio completó ambos pasos y accedió correctamente al Okta Dashboard.

Para verificar el resultado, se consultó **Reports → System Log**.

Se identificaron los siguientes eventos:

| Hora | Evento | Resultado |
|---|---|---|
| 18:34:37 | Evaluation of sign-on policy | CHALLENGE |
| 18:34:39 | User login to Okta | SUCCESS |
| 18:34:54 | Authentication of user via MFA | SUCCESS |
| 18:34:55 | User single sign on to app | SUCCESS |

El evento de evaluación identificaba expresamente la regla `Mariscos Recio - MFA`.

El resultado `CHALLENGE` indicaba que Okta había solicitado completar los requisitos de autenticación. No representaba un error.

Los eventos posteriores confirmaron que Antonio superó el proceso y accedió al Dashboard.

**Evidencia 01 — Autenticación multifactor**

![Evaluación de la política MFA y autenticación correcta de Antonio Recio](screenshots/01-ArecioMFA.png)

La captura muestra la evaluación de la regla, la autenticación MFA correcta y el acceso al Dashboard.

Esta prueba confirmó el funcionamiento de los requisitos de MFA establecidos para la sesión global de Antonio.

### 4.4. Creación de la App Sign-in Policy

Una vez validada la autenticación global, se preparó una política específica para proteger una aplicación de Mariscos Recio.

Desde **Security → Authentication Policies**, se creó:

**`Acceso seguro Mariscos Recio`**

La política se diseñó para exigir autenticación resistente al phishing a los miembros del grupo `Mariscos Recio`.

Se añadió una regla con prioridad 1:

**`Acceso resistente al phishing`**

| Parámetro | Configuración |
|---|---|
| User's group membership includes | Mariscos Recio |
| Access | Allowed after successful authentication |
| User must authenticate with | Any 2 factor types |
| Possession factor constraints | Phishing resistant |
| Require user interaction | Enabled |
| Authentication methods | Allow any method that can meet the requirement |
| Prompt for authentication | Every time user signs in to resource |

La regla admitía autenticadores compatibles con los requisitos establecidos, como Okta Verify FastPass o Passkey (FIDO2 WebAuthn).

Una combinación de contraseña y código TOTP no satisfacía por sí sola el requisito de resistencia al phishing.

En esta fase se conservó temporalmente la Catch-all Rule existente para revisar posteriormente su comportamiento.

### 4.5. Creación de la aplicación SAML 2.0

Para probar la política sobre una aplicación concreta, se creó una integración personalizada desde:

**Applications → Applications → Create App Integration**

Se seleccionó **SAML 2.0** como método de inicio de sesión.

**Nombre:** `Mariscos Recio - Portal de Pedidos`

En lugar de desarrollar una aplicación desde cero, se utilizó IAMShowcase como Service Provider de demostración.

Se descargaron sus metadatos SAML y se identificaron los valores necesarios para establecer la integración:

| Campo | Valor |
|---|---|
| Single sign-on URL | `https://sptest.iamshowcase.com/acs` |
| Audience URI (SP Entity ID) | `IAMShowcase` |
| Name ID format | Unspecified |
| Application username | Okta username |
| Default RelayState | Vacío |

La URL ACS corresponde al endpoint donde el Service Provider recibe la respuesta SAML.

El identificador `IAMShowcase` determina la audiencia a la que va dirigida la aserción.

Antes de finalizar la integración, se utilizó **Preview the SAML Assertion** para revisar el XML generado.

La vista previa confirmó que los campos `Recipient` y `Audience` contenían los valores esperados.

Esta revisión no se consideró una prueba de SSO, ya que todavía no se había ejecutado una federación real con el Service Provider.

Después de completar el asistente, se comprobó que la aplicación estaba activa y disponía de un certificado de firma SHA-2 activo.

Finalmente, se realizaron dos configuraciones:

1. Se asignó la aplicación al grupo `Mariscos Recio`.
2. Se vinculó la App Sign-in Policy `Acceso seguro Mariscos Recio` a la aplicación.

De esta forma, Antonio tenía la aplicación asignada y debía cumplir los requisitos específicos de autenticación para acceder a ella.

El nombre del Portal de Pedidos es parte del escenario ficticio. El destino real de la federación fue IAMShowcase, un servicio externo utilizado exclusivamente para pruebas.

### 4.6. Segunda prueba: MFA convencional insuficiente

Con la aplicación y su política configuradas, Antonio inició sesión en Okta y accedió al Dashboard.

A continuación, seleccionó `Mariscos Recio - Portal de Pedidos`.

Okta volvió a solicitar una verificación de identidad, aunque Antonio ya disponía de una sesión global activa.

Durante el proceso se introdujeron la contraseña y un código TOTP de Okta Verify.

Sin embargo, completar esas verificaciones no fue suficiente para acceder a la aplicación.

Okta mostró una pantalla que exigía configurar un método de seguridad adicional:

**`Obligatoria ahora → Clave de acceso`**

Esto era coherente con la condición `Phishing resistant` de nuestra App Sign-in Policy.

**Evidencia 02 — Passkey obligatoria**

![Okta exige una passkey para acceder al Portal de Pedidos](screenshots/02-PasskeyObligatoria.png)

La prueba permitió comprobar que utilizar dos factores no implica necesariamente satisfacer una política que exige autenticación resistente al phishing.

Mientras que los códigos TOTP pueden ser utilizados en determinados ataques de phishing en tiempo real, FIDO2 WebAuthn incorpora mecanismos criptográficos vinculados al origen legítimo del servicio.

### 4.7. Registro de una passkey con Windows Hello

Desde la pantalla de inscripción obligatoria, se inició el registro de una passkey para Antonio Recio.

Okta presentó la configuración de un autenticador basado en FIDO2 WebAuthn.

Windows 11 ofreció guardar la credencial en el dispositivo mediante **Seguridad de Windows (Windows Hello)**.

Se completó la verificación local correspondiente y se registró la passkey.

Durante este proceso no se modificaron las políticas de inscripción existentes ni se eliminaron otros métodos de autenticación de Antonio.

Una vez completado el registro, el flujo de acceso continuó hacia el Service Provider.

### 4.8. Verificación del SSO SAML

Tras registrar la passkey, Antonio consiguió acceder al servicio IAMShowcase.

La página de destino mostró el siguiente mensaje:

`You successfully federated into this demo site!`

También identificó al usuario mediante el valor:

`NameID: arecio@montepinar.com`

**Evidencia 03 — Federación SAML completada**

![Federación SAML correcta de Antonio Recio con IAMShowcase](screenshots/03-ArecioPasskey.png)

Esta evidencia confirmó que la respuesta SAML permitió completar la federación con el Service Provider de pruebas.

Posteriormente, se revisaron los eventos correspondientes en System Log.

El 26 de noviembre de 2026, a las 19:38:22, se registraron las siguientes operaciones:

| Evento | Resultado |
|---|---|
| Activate factor for user | SUCCESS |
| Evaluation of sign-on policy | ALLOW |
| Verify user identity | SUCCESS |
| User single sign on to app | SUCCESS |

El evento de activación identificó un autenticador denominado `Windows Hello Hardware Authenticator`.

Por su parte, el evento `Verify user identity` mostró entre sus métodos `Password`, `Okta Verify` y `Security Key or Biometric`.

La evaluación de la regla `Acceso resistente al phishing` devolvió `ALLOW`.

**Evidencia 04 — Auditoría de autenticación resistente al phishing**

![Registro de la passkey, evaluación de política y acceso autorizado](screenshots/04-AuditoriaPasskey.png)

Los registros mostraron que Okta había permitido el acceso después de completar las comprobaciones exigidas por la política.

### 4.9. Comprobación de la reautenticación

La App Sign-in Policy se había configurado con el siguiente requisito:

`Prompt for authentication → Every time user signs in to resource`

Para comprobarlo, Antonio volvió al Okta Dashboard sin cerrar su sesión global.

Después seleccionó nuevamente `Mariscos Recio - Portal de Pedidos`.

Okta ofreció utilizar la passkey registrada mediante Windows Hello.

Tras completar la verificación, Antonio volvió a acceder correctamente a IAMShowcase.

Esta prueba confirmó que mantener una sesión global activa en Okta no eliminaba los requisitos de autenticación específicos establecidos para la aplicación.

No fue necesario registrar otra passkey.

### 4.10. Endurecimiento de la Catch-all Rule

Durante la revisión de seguridad se comprobó que la política `Acceso seguro Mariscos Recio` tenía una Catch-all Rule que permitía el acceso mediante autenticación resistente al phishing.

Aunque esta regla también exigía requisitos fuertes, podía permitir el acceso a usuarios que no pertenecieran al grupo `Mariscos Recio`, siempre que tuvieran la aplicación asignada y satisficieran sus condiciones.

Para restringir el acceso exclusivamente al personal autorizado, se modificó la regla:

**`Catch-all Rule → Access: Denied`**

La configuración final quedó así:

| Prioridad | Regla | Resultado |
|---|---|---|
| 1 | Acceso resistente al phishing | Permitir a los miembros de Mariscos Recio que cumplan los requisitos |
| 2 | Catch-all Rule | Denegar cualquier otra solicitud |

Este diseño aplica el principio de *default deny*.

Después del cambio, se comprobó que Antonio seguía accediendo correctamente al Portal de Pedidos utilizando su passkey.

### 4.11. Prueba negativa con Javier Maroto

Para verificar que la Catch-all Rule funcionaba, se utilizó la identidad de Javier Maroto.

Desde la cuenta Super Administrator, se asignó temporalmente la aplicación `Mariscos Recio - Portal de Pedidos` a Javier.

No se le incorporó al grupo `Mariscos Recio`.

Por tanto, Javier disponía de la aplicación en su Dashboard, pero no cumplía la condición de pertenencia establecida en la primera regla de la App Sign-in Policy.

Durante el primer intento se produjo un problema de autenticación.

System Log registró varios eventos con el resultado:

`FAILURE: INVALID_CREDENTIALS`

Estos eventos estaban relacionados con el inicio de sesión en Okta Dashboard, por lo que no podían considerarse evidencia de una denegación de acceso al Portal de Pedidos.

Se investigó el problema y se restableció la contraseña de Javier mediante una credencial temporal.

Después de completar el cambio de contraseña, Javier pudo iniciar sesión correctamente en Okta.

A continuación, intentó acceder a `Mariscos Recio - Portal de Pedidos`.

Okta mostró el mensaje:

**«No tiene permiso para realizar la acción solicitada».**

En System Log se localizaron dos evaluaciones de la política con resultado `DENY`.

| Campo | Resultado |
|---|---|
| Fecha | 26/11/2026 |
| Hora | 20:34:08 |
| Actor | Javier Maroto |
| Evento | Evaluation of sign-on policy |
| Aplicación | Mariscos Recio - Portal de Pedidos |
| Regla | Catch-all Rule |
| Resultado | DENY |

**Evidencia 05 — Acceso denegado por política**

![Acceso denegado a Javier Maroto mediante Catch-all Rule](screenshots/05-JaviAccesoDenegado.png)

La prueba confirmó que Javier podía autenticarse correctamente en Okta y tener la aplicación asignada, pero que la App Sign-in Policy impedía su acceso.

Esto permitió distinguir claramente entre **autenticación, asignación de aplicaciones y autorización de acceso**.

### 4.12. Restauración del entorno

Después de completar la prueba negativa, se retiró la asignación temporal de Javier Maroto al Portal de Pedidos.

Se conservaron las configuraciones necesarias para el funcionamiento del laboratorio:

- Grupo `Mariscos Recio`, con Antonio como miembro.
- Global Session Policy `MFA Mariscos Recio`.
- App Sign-in Policy `Acceso seguro Mariscos Recio`.
- Aplicación SAML `Mariscos Recio - Portal de Pedidos`.
- Passkey de Antonio registrada mediante Windows Hello.

Las políticas existentes de Recursos Humanos y de la Junta permanecieron sin modificaciones.

Con esta restauración, el acceso a la aplicación volvió a quedar asignado únicamente al grupo `Mariscos Recio`.

## 5. Pruebas y resultados

Una vez configuradas las políticas de autenticación y la integración SAML 2.0, se realizaron distintas pruebas para verificar cómo respondía Okta ante solicitudes de acceso legítimas y no autorizadas.

Las comprobaciones se llevaron a cabo utilizando las identidades de Antonio Recio y Javier Maroto, con resultados contrastados mediante la consola de administración, el Service Provider de pruebas y los eventos de System Log.

### 5.1. Pruebas funcionales

| Prueba | Acción realizada | Resultado observado | Estado |
|---|---|---|---|
| 01. Autenticación multifactor | Iniciar sesión como Antonio con la Global Session Policy `MFA Mariscos Recio`. | Okta solicita contraseña y Okta Verify. | Correcto |
| 02. Evaluación de política global | Revisar el inicio de sesión de Antonio en System Log. | La regla `Mariscos Recio - MFA` aparece en un evento `CHALLENGE`, seguido de autenticación correcta. | Verificado |
| 03. Protección de la aplicación | Asociar `Acceso seguro Mariscos Recio` al Portal de Pedidos. | La aplicación queda protegida mediante una App Sign-in Policy específica. | Correcto |
| 04. MFA convencional insuficiente | Intentar acceder utilizando contraseña y código TOTP. | Okta exige registrar una passkey antes de continuar. | Verificado |
| 05. Registro de passkey | Registrar un autenticador FIDO2 mediante Windows Hello. | Okta registra correctamente el nuevo método de seguridad. | Correcto |
| 06. Federación SAML | Completar el acceso al Service Provider IAMShowcase. | El servicio confirma la federación y muestra el NameID de Antonio. | Correcto |
| 07. Auditoría del acceso | Revisar los eventos de autenticación y SSO. | Se identifican eventos `SUCCESS` y una evaluación `ALLOW`. | Verificado |
| 08. Reautenticación | Volver al Portal de Pedidos con una sesión global activa. | Okta vuelve a ofrecer la passkey y permite completar el acceso. | Correcto |
| 09. Denegación por defecto | Configurar la Catch-all Rule con `Access: Denied`. | Las solicitudes que no coinciden con la regla principal quedan sujetas a denegación. | Configurado |
| 10. Acceso autorizado tras el cambio | Repetir el acceso de Antonio con su passkey. | La aplicación continúa siendo accesible para Antonio. | Correcto |
| 11. Acceso no autorizado | Asignar temporalmente la aplicación a Javier, sin incluirlo en `Mariscos Recio`. | Okta deniega el acceso mediante la Catch-all Rule. | Verificado |
| 12. Restauración | Retirar la asignación temporal de Javier. | Se conserva el acceso asignado al grupo `Mariscos Recio`. | Completado |

Las pruebas confirmaron que los requisitos de autenticación podían variar según el recurso solicitado y que una sesión global válida no garantizaba automáticamente el acceso a todas las aplicaciones.

### 5.2. Comparación de los mecanismos de autenticación

Durante el laboratorio se comprobaron dos escenarios.

**Escenario A: acceso a Okta Dashboard**

Antonio inició sesión utilizando contraseña y Okta Verify.

La Global Session Policy `MFA Mariscos Recio` exigía autenticación multifactor, y los eventos posteriores confirmaron que el proceso se completó correctamente.

**Escenario B: acceso al Portal de Pedidos**

Antonio ya disponía de una sesión global activa, pero la App Sign-in Policy exigía autenticación resistente al phishing.

La combinación de contraseña y código TOTP no fue suficiente para completar el acceso.

Okta solicitó registrar una passkey mediante Windows Hello. Tras finalizar el registro, la política devolvió `ALLOW` y se completó la federación SAML.

| Característica | Contraseña + TOTP | Passkey FIDO2 WebAuthn |
|---|---|---|
| Autenticación multifactor | Sí | Puede satisfacer requisitos multifactor mediante verificación local |
| Resistencia al phishing | No | Sí, mediante vinculación criptográfica al origen |
| Introducción de códigos temporales | Sí | No |
| Método utilizado | Password + Okta Verify | Windows Hello |
| Resultado en el Portal de Pedidos | Insuficiente por sí solo | Acceso permitido tras satisfacer la política |

La comparación demuestra que **utilizar varios factores no garantiza automáticamente que la autenticación sea resistente al phishing**.

### 5.3. Validación de la federación SAML

La integración `Mariscos Recio - Portal de Pedidos` utilizó Okta como Identity Provider e IAMShowcase como Service Provider.

La configuración incluyó:

- ACS: `https://sptest.iamshowcase.com/acs`
- Audience URI: `IAMShowcase`
- NameID: nombre de usuario de Okta

La vista previa de la aserción permitió comprobar inicialmente los valores de `Recipient` y `Audience`.

Posteriormente, el acceso real al Service Provider confirmó que la federación se había completado correctamente.

IAMShowcase mostró el mensaje:

`You successfully federated into this demo site!`

También identificó al usuario mediante:

`NameID: arecio@montepinar.com`

Esta prueba validó el funcionamiento del flujo de federación en el entorno de demostración utilizado.

No se desarrolló una aplicación empresarial propia ni se realizaron pruebas de aprovisionamiento SCIM.

### 5.4. Prueba negativa: acceso denegado a Javier Maroto

Para comprobar el funcionamiento de la regla de denegación por defecto, se asignó temporalmente el Portal de Pedidos a Javier Maroto.

Javier no pertenecía al grupo `Mariscos Recio`, por lo que no cumplía la condición de la regla prioritaria.

Después de resolver un problema inicial con sus credenciales, consiguió autenticarse correctamente en Okta.

Sin embargo, al intentar abrir el Portal de Pedidos, recibió el mensaje:

**«No tiene permiso para realizar la acción solicitada».**

System Log confirmó que la denegación procedía de la Catch-all Rule.

| Campo | Resultado |
|---|---|
| Fecha | 26/11/2026 |
| Hora | 20:34:08 |
| Actor | Javier Maroto |
| Evento | Evaluation of sign-on policy |
| Aplicación | Mariscos Recio - Portal de Pedidos |
| Regla | Catch-all Rule |
| Resultado | DENY |

Esta prueba demostró que **tener una aplicación asignada y una sesión válida en Okta no garantiza que el usuario esté autorizado para acceder al recurso**.

### 5.5. Comparación de accesos

| Condición | Antonio Recio | Javier Maroto |
|---|---|---|
| Cuenta activa | Sí | Sí |
| Inicio de sesión en Okta | Correcto | Correcto tras resolver las credenciales |
| Aplicación asignada durante la prueba | Sí | Sí |
| Miembro de `Mariscos Recio` | Sí | No |
| Regla aplicada | Acceso resistente al phishing | Catch-all Rule |
| Resultado de la política | ALLOW | DENY |
| Acceso al Service Provider | Permitido | Denegado |

La comparación permitió validar tanto la regla de acceso autorizado como la regla de denegación por defecto.

### 5.6. Resultado final

La configuración permitió aplicar requisitos diferentes en función del recurso solicitado.

Antonio pudo establecer una sesión global mediante contraseña y Okta Verify, pero necesitó satisfacer una App Sign-in Policy resistente al phishing para acceder al Portal de Pedidos.

El registro de una passkey con Windows Hello permitió completar el proceso y federarse correctamente con IAMShowcase.

Por su parte, Javier consiguió iniciar sesión en Okta y tenía asignada temporalmente la aplicación, pero la Catch-all Rule impidió el acceso.

Todas las operaciones principales quedaron respaldadas por pruebas funcionales y eventos de System Log.

**Resultado del laboratorio:** se verificó un modelo de autenticación reforzada basado en políticas de sesión y de aplicación, con MFA convencional, passkeys FIDO2, federación SAML y controles de acceso permitidos y denegados.

## 6. Problemas encontrados y decisiones técnicas

Durante el laboratorio surgieron varias situaciones que requirieron revisar las políticas existentes, interpretar eventos de auditoría y distinguir problemas de autenticación de decisiones de autorización.

### 6.1. Existencia de políticas de autenticación anteriores

Al revisar el entorno se identificaron políticas de inscripción de autenticadores asociadas a los grupos `GRP-RH` y `Junta`.

Antonio Recio pertenecía a `Junta`, por lo que ya estaba incluido en una política que exigía contraseña y Okta Verify.

También existía una Global Session Policy específica para `GRP-RH`, además de la política predeterminada de la organización.

Modificar estas configuraciones podía afectar a usuarios y pruebas de otros laboratorios.

**Decisión adoptada:** crear el grupo `Mariscos Recio` y una Global Session Policy independiente, conservando las políticas existentes.

La nueva política se situó por encima de `Default Policy`.

Esta decisión permitió delimitar los requisitos adicionales de MFA al grupo utilizado en el laboratorio.

### 6.2. Dos factores no satisfacían la resistencia al phishing

Durante el primer intento de acceso al Portal de Pedidos, Antonio introdujo su contraseña y un código TOTP de Okta Verify.

Aunque había utilizado dos factores, Okta no permitió completar directamente el acceso.

En su lugar, mostró una pantalla que exigía registrar una passkey.

**Causa identificada:** la App Sign-in Policy tenía activada la restricción `Phishing resistant`.

Una contraseña y un código TOTP pueden satisfacer determinados requisitos de MFA, pero no equivalen a un método de autenticación resistente al phishing.

**Solución aplicada:** registrar una passkey FIDO2 mediante Windows Hello.

Después del registro, Okta evaluó la regla con resultado `ALLOW` y Antonio consiguió completar la federación SAML.

Este comportamiento permitió comprobar que la selección de autenticadores debe responder a los requisitos específicos de seguridad, no únicamente al número de factores utilizados.

### 6.3. La Catch-all Rule permitía solicitudes fuera del grupo previsto

Inicialmente, la política `Acceso seguro Mariscos Recio` contenía una Catch-all Rule que permitía el acceso mediante dos tipos de factores y autenticación resistente al phishing.

Aunque sus requisitos eran exigentes, la regla no estaba limitada al grupo `Mariscos Recio`.

Por tanto, un usuario que no perteneciera a ese grupo podría haber coincidido con la Catch-all Rule si tenía la aplicación asignada y satisfacía sus condiciones.

**Decisión adoptada:** cambiar la Catch-all Rule a `Access: Denied`.

La política final quedó organizada de la siguiente manera:

| Prioridad | Regla | Acción |
|---|---|---|
| 1 | Acceso resistente al phishing | Permitir a Mariscos Recio tras autenticación válida |
| 2 | Catch-all Rule | Denegar las demás solicitudes |

La configuración se comprobó posteriormente mediante una prueba positiva con Antonio y una prueba negativa con Javier.

La denegación de Javier quedó registrada explícitamente en System Log.

### 6.4. Error de autenticación durante la prueba negativa

Durante el primer intento de acceso con Javier Maroto, Okta mostró un error de inicio de sesión.

Al revisar System Log, se encontraron eventos como:

`Authentication of user via MFA — FAILURE: INVALID_CREDENTIALS`

Estos registros indicaban que Javier no había conseguido completar correctamente la autenticación mediante contraseña.

El evento afectaba al acceso a Okta Dashboard, no al Portal de Pedidos.

Por tanto, **no era válido utilizar ese error como prueba de que la App Sign-in Policy estaba denegando el acceso**.

Se revisó el estado de Javier desde Universal Directory y se comprobó que la cuenta permanecía `Active`.

**Solución aplicada:** restablecer la contraseña mediante una credencial temporal y completar el cambio durante el siguiente inicio de sesión.

Después de resolver el problema, Javier accedió correctamente al Okta Dashboard.

A continuación, volvió a intentar abrir el Portal de Pedidos.

Esta vez, System Log registró:

`Evaluation of sign-on policy — DENY`

El evento identificaba expresamente la aplicación y la Catch-all Rule.

La incidencia permitió diferenciar dos situaciones:

- **Fallo de autenticación:** el usuario no consigue demostrar correctamente su identidad.
- **Denegación de acceso:** el usuario puede estar autenticado, pero una política impide acceder a un recurso determinado.

Esta distinción es fundamental durante la investigación de incidencias relacionadas con identidades y accesos.

### 6.5. Diferenciar la vista previa SAML de una federación real

Durante la creación de la integración SAML se utilizó la opción `Preview the SAML Assertion`.

El XML mostrado incluía los valores esperados de `Recipient` y `Audience`.

Sin embargo, la vista previa no demostraba que el Service Provider pudiera recibir y procesar correctamente una respuesta SAML real.

**Decisión adoptada:** completar el flujo de autenticación hasta IAMShowcase y comprobar el resultado desde el propio Service Provider.

El servicio confirmó que la federación se había completado correctamente e identificó a Antonio mediante su NameID.

Esta comprobación permitió diferenciar una integración configurada de un inicio de sesión federado realmente ejecutado.

### 6.6. Limitaciones del entorno de pruebas

El laboratorio utilizó Okta Integrator Free Plan e IAMShowcase como Service Provider de demostración.

La aplicación `Mariscos Recio - Portal de Pedidos` representa un recurso empresarial ficticio, pero no se desarrolló un portal real de gestión de pedidos.

Tampoco se configuró aprovisionamiento SCIM ni se comprobó la creación de cuentas en un directorio externo.

Las pruebas se centraron en la autenticación, las políticas de acceso y la federación SAML.

Asimismo, se utilizó Windows Hello para registrar una passkey en un dispositivo de laboratorio. No se implementó una solución corporativa de gestión de dispositivos ni de recuperación de autenticadores.

Estas limitaciones se mantuvieron explícitas para no atribuir al laboratorio capacidades que no fueron configuradas o verificadas.

IAMShowcase acepta aserciones procedentes de distintos Identity Providers sin exigir una relación de confianza previamente establecida. Por tanto, las pruebas realizadas demuestran el funcionamiento del flujo SAML iniciado desde Okta, pero no acreditan una relación de confianza segura entre IdP y SP ni una validación de seguridad equivalente a la de un entorno de producción.

## 7. Conclusiones

El incidente de la tarjeta de crédito de Antonio Recio sirvió como punto de partida para implementar un modelo de autenticación reforzada en Okta, combinando **autenticación multifactor (MFA), passkeys FIDO2 WebAuthn y políticas de acceso específicas para aplicaciones**.

El laboratorio permitió comprobar cómo Okta puede aplicar distintos requisitos de autenticación según el recurso solicitado.

Mediante la Global Session Policy `MFA Mariscos Recio`, Antonio tuvo que utilizar contraseña y Okta Verify para establecer una sesión en la organización.

Posteriormente, se configuró la App Sign-in Policy `Acceso seguro Mariscos Recio` para exigir autenticación resistente al phishing al acceder al Portal de Pedidos.

Las pruebas demostraron que la combinación de contraseña y código TOTP no era suficiente para completar ese acceso. Okta exigió registrar una passkey, que se configuró mediante Windows Hello.

Tras completar el registro, Antonio pudo acceder al Service Provider IAMShowcase mediante SAML 2.0. El resultado quedó respaldado por la página de federación correcta y los eventos de autenticación registrados en System Log.

### Autenticación y autorización: dos controles diferentes

Uno de los resultados más importantes fue comprobar que una sesión global activa no garantiza automáticamente el acceso a todas las aplicaciones.

Antonio pudo mantener su sesión en Okta y, aun así, tuvo que realizar una nueva verificación para acceder al Portal de Pedidos.

También se comprobó que la asignación de una aplicación no implica necesariamente que el usuario esté autorizado para utilizarla.

Javier Maroto recibió temporalmente la aplicación y consiguió autenticarse correctamente en Okta. Sin embargo, al no pertenecer al grupo `Mariscos Recio`, su solicitud coincidió con la Catch-all Rule configurada para denegar el acceso.

System Log registró el resultado `DENY`, confirmando que el bloqueo procedía de la política de autenticación de la aplicación.

Esta prueba permitió demostrar la diferencia entre disponer de una identidad válida, tener una aplicación asignada y cumplir las condiciones necesarias para acceder a ella.

### La importancia de investigar los eventos correctos

Durante el primer intento de Javier aparecieron errores `INVALID_CREDENTIALS`.

Inicialmente, estos errores impedían completar la prueba negativa, porque Javier todavía no había conseguido autenticarse correctamente.

Después de restablecer su contraseña y recuperar el acceso al Dashboard, se repitió la prueba.

Solo entonces fue posible confirmar una denegación real mediante la Catch-all Rule.

La incidencia puso de manifiesto la importancia de identificar en qué fase del proceso se produce un fallo antes de atribuirlo a una política concreta.

### Competencias IAM trabajadas

- Configuración de Global Session Policies y App Sign-in Policies.
- Aplicación de autenticación multifactor mediante contraseña y Okta Verify.
- Implementación de autenticación resistente al phishing con passkeys FIDO2 WebAuthn.
- Registro y utilización de credenciales mediante Windows Hello.
- Integración de aplicaciones mediante SAML 2.0.
- Validación de federación entre un Identity Provider y un Service Provider.
- Aplicación del principio de denegación por defecto.
- Comprobación de accesos permitidos y denegados.
- Investigación de errores de autenticación y evaluación de políticas mediante System Log.

### Limitaciones y posibles mejoras

El Portal de Pedidos representaba una aplicación empresarial ficticia. La federación se realizó contra IAMShowcase, un Service Provider de demostración, y no contra una aplicación empresarial desarrollada para el laboratorio.

Tampoco se implementaron controles corporativos de cumplimiento de dispositivos, gestión centralizada de passkeys o procedimientos de recuperación de autenticadores.

Como ampliación, podría evaluarse la aplicación de políticas basadas en el estado del dispositivo y comparar el comportamiento de Windows Hello con Okta Verify FastPass.

Estas funcionalidades no se probaron durante el laboratorio y no forman parte de los resultados acreditados.

**Resultado final:** se implementó y verificó un modelo de autenticación reforzada que combina MFA convencional, autenticación resistente al phishing, federación SAML y autorización basada en políticas. Las pruebas positivas y negativas permitieron comprobar tanto el acceso legítimo como la denegación de solicitudes que no cumplían las condiciones establecidas.

Antonio Recio ya puede acceder a su Portal de Pedidos sin depender exclusivamente de una contraseña. Y aunque en Montepinar cualquiera puede intentar aprovecharse de una tarjeta de crédito extraviada, al menos esta vez Okta ha conseguido impedir que Javi entre donde no le corresponde.

## 8. Referencias

### Documentación oficial de Okta

- [Okta — Global Session Policies](https://help.okta.com/oie/en-us/content/Topics/identity-engine/policies/about-okta-sign-on-policies.htm)
- [Okta — App Sign-in Policies](https://help.okta.com/oie/en-us/Content/topics/identity-engine/policies/about-app-sign-on-policies.htm)
- [Okta — Add an App Sign-in Policy Rule](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/add-app-sign-on-policy-rule.htm)
- [Okta — Phishing-resistant Authentication](https://help.okta.com/oie/en-us/content/topics/identity-engine/authenticators/phishing-resistant-auth.htm)
- [Okta — Create Phishing-resistant App Sign-in Policies](https://help.okta.com/oie/en-us/content/topics/identity-engine/authenticators/pr-set-up-policies.htm)
- [Okta — Authentication Scenarios](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/asop-authentication-scenarios.htm)
- [Okta — Create SAML App Integrations](https://help.okta.com/en-us/Content/topics/apps/apps_app_integration_wizard_saml.htm)

Okta — System Log

### Service Provider de pruebas

- [IAMShowcase — SAML 2.0 Test Service Provider](https://sptest.iamshowcase.com/instructions)

IAMShowcase se utilizó exclusivamente para verificar la federación SAML en un entorno de demostración.

### Referencia del episodio

- [La que se avecina — Temporada 1, episodio 6: «Un voyeur, una inspección y una tarjeta de crédito»](https://www.formulatv.com/series/la-que-se-avecina/capitulos/4522/)

### Laboratorios relacionados

- [Okta 01 — Un presidente, unos privilegios y un Cuqui descontrolado](https://github.com/Malastro/Okta-01-Un-cuqui-presidente-)
- [Okta 02 — Un espetero con poderes limitados](https://github.com/Malastro/Okta-02-Un-Espetero-Con-Poderes-Limitados)

Los personajes, las relaciones y el incidente de la tarjeta de crédito están inspirados en *La que se avecina*. La organización Mirador de Montepinar S. L., el Portal de Pedidos y las situaciones relacionadas con Okta constituyen una adaptación ficticia para realizar prácticas de Identity and Access Management.

Las configuraciones y resultados técnicos descritos corresponden a pruebas realizadas en Okta Integrator Free Plan.
