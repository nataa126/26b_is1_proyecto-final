# Módulo 1: Inicio de Sesión

>
> Equipo 1
>

## Índice

- [Resumen](#resumen)
- [Objetivo y Alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Diagrama de secuencia](#diagrama-de-secuencia)
- [Diagrama de actividades](#diagrama-de-actividades)
- [Diagrama de estados](#diagrama-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Glosario y Abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos No funcionales](#requerimientos-no-funcionales)

# Resumen

El **Módulo de Inicio de Sesión** es el punto central de control de acceso, autenticación y gestión de sesiones del **Sistema Integral de Control Escolar**. Verifica la identidad de cualquier entidad que herede de `Usuario` (Alumno, Profesor, Profesor con función de aplicador, Coordinador académico, Personal de control escolar, Administrador escolar, Secretaria y Directivo) antes de permitirle interactuar con los módulos académicos y administrativos correspondientes a su rol.

> [!NOTE]
> Este módulo **no administra cuentas, roles ni permisos**. Esa responsabilidad pertenece al **Módulo 11: Usuarios** (Equipo 4). Inicio de Sesión **consume** `Usuario`, `Rol` y `Permiso` del Módulo 11. Administra únicamente la **credencial** (`Credencial`), la **credencial biométrica** (`CredencialBiometrica`), los **intentos fallidos** (`IntentoFallido`), las **sesiones** (`Sesion`), los **tokens de recuperación** (`TokenRecuperacion`) y la **bitácora de acceso** (`BitacoraAcceso`).

> [!NOTE]
> `Usuario.estado` (Módulo 11) es distinto de los estados propios de Inicio de Sesión. La habilitación administrativa usa `Habilitada` y `Deshabilitada`. Para autenticar se exige `Habilitada`; cualquier otro valor recibido del módulo externo se rechaza. El bloqueo de acceso (`IntentoFallido.contador >= 3`) y la recuperación de contraseña (`TokenRecuperacion.vigencia`) son estados propios de Inicio de Sesión y **no** cambian `Usuario.estado`.

# Objetivo y Alcance

## Objetivo general

Verificar la identidad de los usuarios mediante credenciales institucionales o biometría, gestionar sesiones activas con expiración automática por inactividad, bloquear el acceso tras intentos fallidos consecutivos, permitir el cierre voluntario de sesión, el cambio de contraseña autenticado y la recuperación de contraseña mediante token temporal, registrando todos los eventos en una bitácora de auditoría.

## Objetivos específicos

- Autenticar usuarios mediante `correo` institucional y `contrasena` contra registros habilitados.
- Permitir la autenticación biométrica mediante huella dactilar o reconocimiento facial (WebAuthn o SDK nativo).
- Bloquear el acceso tras el tercer intento fallido consecutivo.
- Crear, mantener y expirar sesiones activas con límite de 15 minutos de inactividad.
- Permitir el cierre voluntario de sesión invalidando el token en el servidor.
- Permitir el cambio de contraseña validando la contraseña actual.
- Permitir la recuperación de contraseña mediante token temporal enviado al correo institucional.
- Registrar todos los eventos de autenticación en `BitacoraAcceso`.

## Delimitación del alcance

| Dentro del alcance (Inicio de Sesión) | Fuera del alcance (Delegado a otros módulos) |
| :--- | :--- |
| Validación de credenciales (`correo` y `contrasena`). | Alta, registro inicial, asignación de roles y reactivación administrativa de cuentas *(Módulo 11: Usuarios, Equipo 4)*. |
| Autenticación biométrica mediante WebAuthn o SDK nativo. | Captura de la huella o rostro y alta de autenticadores (fuera de este flujo). El servidor conserva únicamente la credencial pública necesaria para verificar la prueba. |
| Creación y expiración automática de sesiones (15 min de inactividad). | Administración de `Usuario`, `Rol`, `Permiso`, `UsuarioRol`, `RolPermiso` *(Módulo 11: Usuarios)*. |
| Bloqueo de acceso tras 3 intentos fallidos consecutivos. | Definición de permisos R/W/X por módulo y función *(Módulo 11: Usuarios)*. |
| Cierre voluntario de sesión. | Navegación y presentación de opciones por rol *(Módulo 12: Menú, Equipo 4)*. |
| Cambio de contraseña autenticado. | Datos académicos del Alumno *(Módulo 1: Alumnos, Equipo 1)*. |
| Recuperación de contraseña mediante token temporal. | Datos del Profesor *(Módulo 3: Profesores, Equipo 3)*. |
| Registro de auditoría en `BitacoraAcceso`. | Periodos, ventanas, inscripciones, calificaciones, exámenes, aulas *(módulos respectivos)*. |

> [!NOTE]
> El bloqueo tras 3 intentos fallidos es **propio de Inicio de Sesión**. **No** cambia `Usuario.estado`. El Administrador escolar reactiva el acceso desde Módulo 11 (resetea `IntentoFallido.contador`). El bloqueo permanece hasta que el Administrador escolar lo reactive; no hay desbloqueo automático.

## Diagramas de contexto

### Contexto de nivel 0 - Inicio de Sesión

**Código fuente:** [`n0-m1-inicio-sesion-contexto.wsd`](../docs/architecture/diagrams/nivel-0-contexto/n0-m1-inicio-sesion-contexto.wsd)

![Contexto de nivel 0 - Inicio de Sesión](../docs/architecture/diagrams/nivel-0-contexto/n0-m1-inicio-sesion-contexto.png)

### Contexto de nivel 1 - Inicio de Sesión

**Código fuente:** [`n1-m1-inicio-sesion-contexto.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-contexto.wsd)

![Contexto de nivel 1 - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-contexto.png)

# Requerimientos funcionales

| ID | Requerimiento |
| :--- | :--- |
| **RF-01** | Autenticación de Usuario: validar `correo` institucional y `contrasena` contra registros habilitados en `BD_Escolar`. |
| **RF-02** | Bloqueo de Acceso: contabilizar los intentos fallidos consecutivos por cuenta. Al alcanzar el tercer intento erróneo, **denegar el acceso** mediante el bloqueo (`IntentoFallido.contador >= 3`). **No** cambiar `Usuario.estado`; el bloqueo es propio de Inicio de Sesión. La reactivación administrativa corresponde al Módulo 11: Usuarios. El bloqueo permanece hasta que el Administrador escolar lo reactive; no hay desbloqueo automático. |
| **RF-03** | Gestión y Expiración de Sesión: generar una instancia de `Sesion` en estado `Activa` con tiempo límite de inactividad de 15 minutos, pasando a `Expirada` si se agota. |
| **RF-04** | Cierre de Sesión: finalizar la sesión activa invalidando el token en el servidor y pasando la sesión a `Cerrada`. |
| **RF-05** | Cambio de Contraseña: actualizar la credencial validando obligatoriamente la contraseña actual. |
| **RF-06** | Recuperación de Contraseña: restablecer una contraseña olvidada mediante token temporal con vigencia limitada enviado al correo institucional. El código se vincula a la cuenta, es de un solo uso y solo se almacena su hash; se verifica vigencia, titularidad, estado habilitado y formato de la nueva contraseña antes de guardar el nuevo hash y consumir el token en una transacción. El cambio no elimina el bloqueo por intentos fallidos. **No** se cambia `Usuario.estado`. |
| **RF-07** | Auditoría de Accesos: registrar todo intento de inicio de sesión (exitoso o fallido), bloqueo, cierre, expiración, cambio o recuperación de contraseña en `BitacoraAcceso`. |
| **RF-08** | Autenticación Biométrica: permitir al Usuario iniciar sesión mediante huella dactilar o reconocimiento facial (WebAuthn o SDK nativo). **La validación biométrica se realiza en el dispositivo del usuario (WebAuthn o SDK nativo); el sistema no almacena huellas ni imágenes faciales.** El sistema valida la **credencial biométrica** (clave pública, contador, dispositivo) contra `CredencialBiometrica`, verificando firma y desafío de un solo uso. Si la credencial es válida, la cuenta está habilitada y no está bloqueada, se crea la `Sesion` y se redirige a `VistaPanelPrincipal`. Si falla, se registra en `BitacoraAcceso` y se ofrece la alternativa de usar contraseña. |

### Trazabilidad de requerimientos y casos de uso

| Requerimiento | Casos de uso / comportamiento | Resultado verificable |
| :--- | :--- | :--- |
| RF-01 | UC-01 | Autenticación válida o rechazo; solo cuenta habilitada. |
| RF-02 | UC-01, UC-05 (consulta de bloqueo) | Tercer intento de contraseña fallido bloquea acceso; desbloqueo exclusivamente administrativo. |
| RF-03 | UC-01, UC-05 y estados de Sesion | Sesión activa, expira al cumplir 15 minutos sin actividad. |
| RF-04 | UC-02 | Sesión cerrada, token invalidado. |
| RF-05 | UC-03 | Contraseña actual validada, nueva credencial actualizada. |
| RF-06 | UC-04 | Token válido consumido una sola vez, contraseña restablecida. |
| RF-07 | UC-01 a UC-05 y expiración | Auditoría de éxitos, fallos, bloqueo, cierre y expiración. |
| RF-08 | UC-05 | Prueba biométrica validada, cuenta habilitada y no bloqueada. |

### Reglas de negocio y precondiciones

- UC-01 y UC-05 no requieren sesión previa; el servidor determina el rol activo entre los roles autorizados por Usuarios. Un intento de contraseña fallido computa para el bloqueo; cancelar o fallar la biometría no incrementa ese contador, pero deja registro. Un ingreso válido reinicia el contador solo si la cuenta no estaba bloqueada.
- UC-02 y UC-03 requieren una sesión activa de la propia cuenta. Toda validación se realiza en servidor. El cierre invalida el token en el servidor; la expiración se comprueba ante cada acceso protegido, invalida el token y genera auditoría.
- UC-04 no requiere sesión previa. El mensaje y código de respuesta al solicitar recuperación son iguales con independencia de si existe la cuenta; el envío se procesa sin revelar el resultado. El token está asociado a la cuenta, no se puede reutilizar y no desbloquea el acceso.
- UC-05 no persiste datos biométricos brutos. Se verifica una prueba criptográfica frente al desafío, clave pública y contador cuando corresponde. La credencial debe haber sido registrada previamente mediante un proceso autorizado externo a este flujo.

## Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
| :--- | :--- | :--- |
| **Usuario** | Clase padre de todos los perfiles del sistema escolar. Agrupa los atributos y métodos de autenticación compartidos. | Iniciar sesión (credenciales o biometría), cerrar sesión, cambiar contraseña y recuperar contraseña. |
| **Alumno** | Estudiante inscrito en un programa educativo. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Profesor** | Docente que imparte una o más asignaturas. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Profesor con función de aplicador** | Profesor que también participa en la aplicación de evaluaciones. | Hereda de `Profesor`. Puede ejecutar UC-01 a UC-05. |
| **Coordinador académico** | Responsable académico de supervisar y mantener la estructura curricular. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Personal de control escolar** | Personal administrativo que valida y registra actos académicos oficiales. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Administrador escolar** | Usuario responsable de las cuentas y autorizaciones. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Secretaria** | Consulta o atiende las funciones asignadas a su perfil. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |
| **Directivo** | Consulta la información autorizada para su función. | Hereda de `Usuario`. Puede ejecutar UC-01 a UC-05. |

### Casos de uso

| ID | Operación | Actor | Condición de éxito | Resultado |
|---|---|---|---|---|
| UC-01 | Iniciar Sesión con Credenciales | Usuario | Cuenta Habilitada, no bloqueada, credenciales válidas | Sesión activa |
| UC-02 | Cerrar Sesión | Usuario | Sesión activa | Sesión cerrada |
| UC-03 | Cambiar Contraseña | Usuario | Sesión activa, contraseña actual válida | Contraseña actualizada |
| UC-04 | Recuperar Contraseña | Usuario | Cuenta Habilitada, token válido | Contraseña restablecida |
| UC-05 | Iniciar Sesión con Biometría | Usuario | Credencial biométrica válida, cuenta Habilitada, no bloqueada | Sesión activa |

## Diagrama de casos de uso

**Código fuente:** [`n1-m1-inicio-sesion-dcu.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcu.wsd)

![Casos de Uso - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcu.png)

El actor general **Usuario** agrupa las operaciones comunes a todos los perfiles. **Profesor con función de aplicador** especializa a **Profesor** y, por transitividad, hereda los cinco casos de uso de Usuario. Las validaciones de credenciales, biometría y bloqueo son pasos internos de los casos de uso correspondientes, detallados en los diagramas de secuencia y actividades; no se presentan como casos de uso adicionales. El acceso a UC-02 y UC-03 requiere sesión activa, y UC-05 requiere una credencial biométrica previamente registrada, conforme a las reglas de negocio.

## Diagrama de componentes

### UC-01: Iniciar Sesión con Credenciales

**Código fuente:** [`n1-m1-inicio-sesion-dco-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu01.wsd)

![Componentes UC-01: Iniciar Sesión con Credenciales](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu01.png)

### UC-02: Cerrar Sesión

**Código fuente:** [`n1-m1-inicio-sesion-dco-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu02.wsd)

![Componentes UC-02: Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu02.png)

### UC-03: Cambiar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dco-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu03.wsd)

![Componentes UC-03: Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu03.png)

### UC-04: Recuperar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dco-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu04.wsd)

![Componentes UC-04: Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu04.png)

### UC-05: Iniciar Sesión con Biometría

**Código fuente:** [`n1-m1-inicio-sesion-dco-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu05.wsd)

![Componentes UC-05: Iniciar Sesión con Biometría](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dco-cu05.png)

## Diagrama de secuencia

### UC-01: Iniciar Sesión con Credenciales

**Código fuente:** [`n1-m1-inicio-sesion-dse-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu01.wsd)

![Secuencia UC-01: Iniciar Sesión con Credenciales](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu01.png)

### UC-02: Cerrar Sesión

**Código fuente:** [`n1-m1-inicio-sesion-dse-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu02.wsd)

![Secuencia UC-02: Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu02.png)

### UC-03: Cambiar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dse-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu03.wsd)

![Secuencia UC-03: Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu03.png)

### UC-04: Recuperar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dse-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu04.wsd)

![Secuencia UC-04: Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu04.png)

### UC-05: Iniciar Sesión con Biometría

**Código fuente:** [`n1-m1-inicio-sesion-dse-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu05.wsd)

![Secuencia UC-05: Iniciar Sesión con Biometría](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dse-cu05.png)

## Diagrama de actividades

### UC-01: Iniciar Sesión con Credenciales

**Código fuente:** [`n1-m1-inicio-sesion-dac-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu01.wsd)

![Actividad UC-01: Iniciar Sesión con Credenciales](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu01.png)

### UC-02: Cerrar Sesión

**Código fuente:** [`n1-m1-inicio-sesion-dac-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu02.wsd)

![Actividad UC-02: Cerrar Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu02.png)

### UC-03: Cambiar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dac-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu03.wsd)

![Actividad UC-03: Cambiar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu03.png)

### UC-04: Recuperar Contraseña

**Código fuente:** [`n1-m1-inicio-sesion-dac-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu04.wsd)

![Actividad UC-04: Recuperar Contraseña](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu04.png)

### UC-05: Iniciar Sesión con Biometría

**Código fuente:** [`n1-m1-inicio-sesion-dac-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu05.wsd)

![Actividad UC-05: Iniciar Sesión con Biometría](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dac-cu05.png)

## Diagrama de estados

### Estados administrativos de la cuenta (M11, referencia externa)

**Código fuente:** [`n1-m1-inicio-sesion-des-cuenta-usuario.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-cuenta-usuario.wsd)

![Estados administrativos de la cuenta (M11, referencia externa)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-cuenta-usuario.png)

### Estados de la clase Sesion

**Código fuente:** [`n1-m1-inicio-sesion-des-sesion.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-sesion.wsd)

![Estados de la clase Sesion](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-sesion.png)

### Estados del bloqueo por intentos fallidos

**Código fuente:** [`n1-m1-inicio-sesion-des-intento-fallido.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-intento-fallido.wsd)

![Estados del bloqueo por intentos fallidos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-intento-fallido.png)

### Estados del token de recuperación

**Código fuente:** [`n1-m1-inicio-sesion-des-token-recuperacion.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-token-recuperacion.wsd)

![Estados del token de recuperación](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-des-token-recuperacion.png)

## Diagrama de clases

**Código fuente:** [`n1-m1-inicio-sesion-dcl.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcl.wsd)

![Diagrama de Clases - Inicio de Sesión](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-inicio-sesion-dcl.png)

### Diccionario de entidades propias

| Entidad | Identificador y referencias | Campos relevantes / restricciones |
| :--- | :--- | :--- |
| `Credencial` | `idUsuario` PK/FK a Usuarios | Hash vigente de contraseña y fecha de actualización. Una credencial vigente por cuenta. |
| `CredencialBiometrica` | `idCredencialBiometrica` PK; `idUsuario` FK | Clave pública, contador (cuando el autenticador lo soporta), identificador de dispositivo y fecha de registro. Sin huellas ni imágenes faciales. |
| `IntentoFallido` | `idUsuario` PK/FK | Contador, indicador de bloqueo, último intento; bloqueo al tercer fallo consecutivo de contraseña. |
| `Sesion` | `idSesion` PK; `idUsuario` FK | Rol activo autorizado, estado Activa/Cerrada/Expirada, fecha de inicio, último acceso y hash del token. Límite de inactividad de 15 minutos. |
| `TokenRecuperacion` | `idToken` PK; `idUsuario` FK | Hash del código, vigencia y marca de usado. Consumo atómico, no reutilizable. |
| `BitacoraAcceso` | `idRegistro` PK; `idUsuario` FK opcional cuando no se identifica la cuenta | Fecha y hora, IP, tipo de evento, éxito/fracaso. Solo inserción; no registra secretos. |

> [!IMPORTANT]
> **Contrato pendiente de homologación con Usuarios (M11):** la versión consultada de su diccionario incluye `Bloqueada` y `EnRecuperacion` en `Usuario.estado`. Este módulo propone mantener esos estados en `IntentoFallido` y `TokenRecuperacion` respectivamente, sin escribir el estado administrativo externo. Hasta acordarlo, únicamente se acepta `Habilitada` para iniciar sesión y no se modifica el diccionario de otro equipo.

## Glosario y Abreviaturas

| Término / Abreviatura | Definición |
| :--- | :--- |
| Autenticación | Proceso mediante el cual el sistema verifica que las credenciales (correo y contrasena) coinciden con un registro válido y habilitado. |
| BitacoraAcceso | Registro append-only (solo inserción) de auditoría de los eventos de autenticación, con fecha, hora, IP, tipo de evento y resultado. No se modifica ni se elimina; cada registro es un nuevo asiento. |
| Bloqueo de Acceso | Restricción de acceso (IntentoFallido.contador >= 3) tras tres intentos fallidos consecutivos. No cambia Usuario.estado. Permanece hasta que el Administrador escolar lo reactive (Módulo 11). No hay desbloqueo automático. |
| Credencial Biométrica | Credencial biométrica registrada en CredencialBiometrica (clave pública, contador, dispositivo) que permite iniciar sesión con huella o rostro. El sistema no almacena huellas ni imágenes faciales. |
| Credenciales | Datos confidenciales (correo institucional y contrasena) que identifican y validan a un usuario. |
| Expiración de Sesión | Finalización automática de una sesión tras 15 minutos de inactividad. |
| Hash Criptográfico | Resultado de una función criptográfica unidireccional aplicada a una contraseña. No es cifrado; es una función de un solo sentido que produce un valor de longitud fija. No permite reconstruir la contraseña original. |
| Sesión | Instancia temporal creada tras una autenticación exitosa que mantiene el estado de acceso (Activa, Cerrada o Expirada). |
| Token de Recuperación | Código temporal, asociado a la cuenta y de un solo uso, enviado al correo institucional; se almacena únicamente su hash. |
| Usuario | Entidad base generalizada que agrupa los atributos y métodos de autenticación compartidos por todos los perfiles. |
| BD | Base de Datos. |
| CU / UC | Caso de Uso. |
| ID | Identificador Único. |
| IP | Protocolo de Internet. |
| RF | Requerimiento Funcional. |
| RNF | Requerimiento No Funcional. |
| SMTP | Protocolo Simple de Transferencia de Correo. |
| UI | Interfaz de Usuario. |
| UML | Lenguaje Unificado de Modelado. |

## Requerimientos No funcionales

| ID | Categoría | Requerimiento |
| :--- | :--- | :--- |
| RNF-01 | Seguridad y Almacenamiento de Contraseñas | Se almacenan solo hashes de contraseña con sal única y un algoritmo de derivación resistente a ataques por fuerza bruta (propuesta: Argon2id, a ratificar por arquitectura). Nunca texto plano ni cifrado reversible. |
| RNF-02 | Privacidad en Recuperación | Ante una solicitud de recuperación de contraseña, la interfaz mostrará un mensaje informativo genérico sin revelar si un correo específico existe o no en la base de datos. |
| RNF-03 | Trazabilidad | Cada registro en BitacoraAcceso debe almacenar identificador único, idUsuario si se conoce, fecha y hora exacta, dirección IP de origen, tipo de evento y resultado booleano (exito). El registro es append-only (solo inserción); no se modifica ni se elimina. |
| RNF-04 | Control de acceso por rol | Solo usuarios con sesión activa y rol autorizado pueden ejecutar operaciones protegidas. Todos los perfiles pueden autenticarse y recuperar su propia contraseña; UC-02 y UC-03 requieren una sesión propia activa y la autorización correspondiente. Usuarios gestiona los permisos. |
| RNF-05 | Integridad de sesión | Una sesión cerrada o expirada no permite acceder al sistema. |
| RNF-06 | Disponibilidad | El módulo debe estar disponible durante el horario de operación de la institución; medir disponibilidad como tiempo de operación efectivo sobre tiempo de servicio programado. Meta propuesta: 99%, a confirmar con arquitectura. |
| RNF-07 | Usabilidad | Toda operación debe devolver confirmación o error accionable, sin revelar cuentas existentes, códigos, credenciales ni datos sensibles. Los formularios muestran etiquetas y errores junto al campo correspondiente. |
