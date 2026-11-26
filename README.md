# Okta 03 — Una tarjeta robada, dos factores y un mayorista cabreado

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
| Certificado de firma activo | SHA-2 |
| Grupo asignado | `Mariscos Recio` |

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
