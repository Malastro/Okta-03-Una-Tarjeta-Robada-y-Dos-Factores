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

