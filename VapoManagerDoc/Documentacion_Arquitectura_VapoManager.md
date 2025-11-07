# Documentación Arquitectura VapoManager

**Autor:**  
**Jose Alejandro Valencia Henao** 

## Tabla de Contenido

- [Documentación Arquitectónica VapoManager](#documentacion-arquitectonica-vapomanager)
  - [Portada](#portada)
- [Drivers Arquitectónicos](#drivers-arquitectonicos)
    - [Hoja: 1. Trade-Off](#hoja-1-trade-off)
    - [Hoja: 2. Mapa de Empatía](#hoja-2-mapa-de-empatia)
    - [Hoja: 3. Escenarios de Calidad](#hoja-3-escenarios-de-calidad)
    - [Hoja: 4. Restricciones Funcionales](#hoja-4-restricciones-funcionales)
    - [Hoja: 5. Restricciones Técnicas Impue](#hoja-5-restricciones-tecnicas-impue)
    - [Hoja: 6. Restricciones Técnicas Adopt](#hoja-6-restricciones-tecnicas-adopt)
    - [Hoja: 7. Restricciones de negocio](#hoja-7-restricciones-de-negocio)
    - [Hoja: Bloques de construcción](#hoja-bloques-de-construccion)
- [Documentación Alternativa de Solución](#documentacion-alternativa-de-solucion)
    - [Hoja: Arquitectura de referencia](#hoja-arquitectura-de-referencia)
    - [Hoja: Arquetipo de referencia](#hoja-arquetipo-de-referencia)
    - [Hoja: AlternativaSoluciónSeleccionada](#hoja-alternativasolucionseleccionada)
    - [Hoja: BloquesConstrucciónAdoptados](#hoja-bloquesconstruccionadoptados)
    - [Hoja: BloquesConstrucciónDesarrollado](#hoja-bloquesconstrucciondesarrollado)
    - [Hoja: Valores](#hoja-valores)
    - [Figura: Arquitectura de referencia](#figura-arquitectura-de-referencia)
    - [Figura: Arquetipo de referencia](#figura-arquetipo-de-referencia)
- [Diagrama de Paquetes](#diagrama-de-paquetes)
    - [Hoja: Diagrama Paquetes](#hoja-diagrama-paquetes)
    - [Hoja: Paquetes](#hoja-paquetes)
    - [Hoja: Diagrama Paquetes Frontend](#hoja-diagrama-paquetes-frontend)
    - [Hoja: Paquetes Frontend](#hoja-paquetes-frontend)
    - [Figura: Diagrama general de paquetes](#figura-diagrama-general-de-paquetes)
    - [Figura: Diagrama de paquetes frontend](#figura-diagrama-de-paquetes-frontend)
- [Diagrama de Componentes:](#diagrama-de-componentes)
    - [Hoja: Diagrama Componentes Backend](#hoja-diagrama-componentes-backend)
    - [Hoja: Componentes Backend](#hoja-componentes-backend)
    - [Hoja: Diagrama Componentes frontend](#hoja-diagrama-componentes-frontend)
    - [Hoja: Componentes Frontend](#hoja-componentes-frontend)
    - [Figura: Diagrama de componentes backend](#figura-diagrama-de-componentes-backend)
    - [Figura: Diagrama de componentes frontend](#figura-diagrama-de-componentes-frontend)
- [Diagrama de Secuencia:](#diagrama-de-secuencia)
    - [Hoja: Diagrama Secuencia](#hoja-diagrama-secuencia)
    - [Hoja: Documentación](#hoja-documentacion)
    - [Figura: Diagrama de secuencia](#figura-diagrama-de-secuencia)

## Documentación Arquitectónica VapoManager

### Portada

(NO ENCONTRADO)

## Drivers Arquitectónicos

#### Hoja: 1. Trade-Off
Trade-Off VapoManager

(No se encontró imagen asociada)

|Atributos de calidad|Prioridad|Prioridad|||||||
|---|---|---|---|---|---|---|---|---|
|||1|2|3|4|5|6|7|
|Experiencia de usuario/ usabilidad|1||||||||
|Confiabilidad|2||||||||
|Disponibilidad|3||||||||
|Rendimiento|4||||||||
|Seguridad|5||||||||
|Capacidad para ser mantenido|6||||||||
|Escalabilidad|7||||||||

#### Hoja: 2. Mapa de Empatía

(No se encontró imagen asociada)

|Atributos de Calidad|Administrador|AsesorComercial|Bodeguero|Cliente|Contador|Proveedor|Puntuación Total|Ponderación Global|
|---|---|---|---|---|---|---|---|---|
|Experiencia de usuario/ usabilidad|1|1|2|1|3|2|10|6%|
|Confiabilidad|3|4|1|3|1|1|13|8%|
|Disponibilidad|4|3|4|2|4|3|20|12%|
|Seguridad|2|5|5|5|2|4|23|14%|
|Rendimiento|5|2|3|4|5|5|24|14%|
|Capacidad para ser mantenido|6|6|6|6|6|6|36|21%|
|Escalabilidad|7|7|7|7|7|7|42|25%|
||28|28|28|28|28|28|168|100%|

#### Hoja: 3. Escenarios de Calidad

(No se encontró imagen asociada)

|Atributo Calidad|Característica|Escenario calidad|||||||||||||Táctica/Estrategia||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||Identificador|Nombre|Tipo|Objetivo|Descripción|Criterio éxito|Fuente del estímulo|Estímulo|Ambiente|Artefacto|Respuesta|Medida de la respuesta|¿Cumplió?|Nombre táctica|Descripción estrategia|
|Confiabilidad|Mantener datos coherentes en todo el sistema|ESC-CAL-Confiabilidad-0001|Consistencia en operaciones confirmadas|Flujo básico|Asegurar que las transacciones se guarden completas y coherentes.|Un pedido registrado debe impactar de manera consistente inventario, reportes y trazabilidad.|Los saldos y reportes reflejan el cambio sin inconsistencias y se conserva trazabilidad.|Cliente realizando un pedido|Pedido grande con múltiples productos|Sistema bajo carga moderada|Módulo de procesamiento de pedidos y base de datos|Registrar toda la operación y actualizar saldos coherentemente|Actualización completada en < 3 s; sin saldos negativos|No|Guardar todo en una sola acción|Ejecutar todos los pasos de la transacción de forma atómica para mantener consistencia.|
|Confiabilidad|Mantener datos coherentes en todo el sistema|ESC-CAL-Confiabilidad-0002|Reversión de operaciones anuladas|Flujo básico|Garantizar que al anular se reviertan todos los efectos.|Un pedido cancelado debe devolver inventario, ajustar totales y mantener trazabilidad.|Inventario y reportes vuelven a su estado anterior; registro de anulación disponible.|Área de ventas|Cancelación de un pedido confirmado|Operación normal|Base de datos de ventas e inventario|Revertir totales y registrar la anulación|Reversión completada en < 5 s; diferencias = 0|No|Reversar todo como estaba|Deshacer los cambios de la operación original y registrar evidencia de la anulación.|
|Confiabilidad|Evitar registros duplicados por reintentos|ESC-CAL-Confiabilidad-0004|Prevención de pedidos duplicados|Flujo básico|Asegurar que múltiples intentos no creen registros adicionales.|Reintentos deben ser reconocidos y vinculados al pedido ya existente.|No se generan duplicados; inventario se descuenta una sola vez.|Asesor de ventas|Reintento de confirmación de pedido|Operación normal|Módulo de pedidos|Identificar y devolver el pedido ya existente|Duplicados = 0; tiempo extra < 1 s|No|Pedido sin duplicados|Detectar intentos repetidos y devolver el mismo pedido.|
|Confiabilidad|Recuperarse de interrupciones|ESC-CAL-Confiabilidad-0005|Reanudación de pedidos interrumpidos|Flujo alterno|Permitir terminar operaciones interrumpidas sin pérdida de datos.|Un pedido interrumpido por conexión debe retomarse o mostrarse completo.|El sistema permite continuar o visualizar el estado ya guardado.|Usuario con conexión inestable|Interrupción durante registro de pedido|Operación degradada|Módulo de pedidos|Mostrar estado real y permitir reanudar la operación|Resolución en < 5 min; duplicados = 0|No|Reanudar la operación|Recordar el estado y guiar al usuario hasta completar o visualizar el pedido.|
|Confiabilidad|No dejar datos a medias ante fallos|ESC-CAL-Confiabilidad-0006|Integridad en fallos de guardado|Flujo excepcional|Evitar registros parciales en caso de error.|Si ocurre un fallo, la transacción debe cancelarse completa y notificarse.|No hay datos incompletos; notificación enviada.|Administrador o bodeguero|Error en operación|Operación anormal|Módulo de inventario y alertas|Cancelar transacción y notificar al usuario y equipo|0 registros parciales; alerta en < 1 min|No|Cancelar y avisar|Abortar la transacción y generar aviso inmediato de corrección.|
|Confiabilidad|Validar entradas antes de guardar|ESC-CAL-Confiabilidad-0007|Validación de campos obligatorios|Flujo básico|Evitar registros con datos faltantes o inválidos.|Un pedido con información incompleta no debe guardarse.|El sistema rechaza la transacción y señala los errores.|Asesor de ventas|Pedido con datos faltantes|Operación normal|Front y back de ventas|Rechazar y guiar al usuario en la corrección|Registros inválidos = 0; mensajes < 300 ms|No|Validar campos obligatorios|Verificar lo mínimo requerido y dar mensajes claros de corrección.|
|Confiabilidad|Evitar claves repetidas|ESC-CAL-Confiabilidad-0008|Unicidad de identificadores|Flujo básico|Garantizar que pedidos y productos tengan códigos únicos.|Un registro duplicado no debe ser aceptado.|El sistema rechaza duplicados y muestra mensaje claro.|Usuario o carga masiva|Registro de código existente|Operación normal|Base de datos transaccional|Bloquear duplicado y notificar|Violaciones de unicidad = 0; tiempo de validación < 1 s|No|Código único obligatorio|Asegurar que cada pedido y producto tenga código irrepetible.|
|Disponibilidad|Sistema disponible para la mayoría de transacciones|ESC-CAL-Disponibilidad-0001|Disponibilidad en transacciones|Flujo básico|Asegurar operación continua en la mayoría de transacciones|El servicio procesa transacciones sin interrupciones apreciables|≥ 95% de transacciones atendidas sin error; ≥ 99% de éxito global|Monitoreo y usuarios|Procesamiento de transacciones|Operación normal|Aplicación, base de datos y observabilidad|Mantener servicio estable y visible en el panel de estado|≥ 95% de transacciones procesadas sin error|No|Monitoreo con panel y alertas|Tablero de métricas y alertas para vigilar disponibilidad y tasa de éxito de transacciones|
|Disponibilidad|Mantenimientos avisados con tiempo|ESC-CAL-Disponibilidad-0002|Mantenimiento anunciado con 24 h|Flujo alterno|Minimizar impacto de ventanas planificadas e informar oportunamente|Se comunica la ventana con anticipación y el servicio entra en modo controlado durante el mantenimiento|≥ 99% de mantenimientos comunicados con ≥ 24 h; 0% de transacciones de escritura aceptadas en la ventana|Equipo de operación|Programación de mantenimiento|Operación planificada|Sistema de avisos y página de estado|Publicar aviso y aplicar modo controlado durante la ventana|≥ 99% de avisos a tiempo; 0% transacciones de escritura procesadas; ≥ 99% restablecimientos sin incidentes|No|Banderas y página de mantenimiento|Activación de anuncio y página de estado; política temporal de solo lectura durante la ventana|
|Disponibilidad|Mantenimientos que se extienden (manejo controlado)|ESC-CAL-Disponibilidad-0003|Extender la ventana si se requiere|Flujo excepcional|Controlar extensiones sin comprometer integridad|Si la ventana se amplía, se actualiza el aviso y se mantiene el control de cambios hasta verificar salud|100% de extensiones documentadas; 0% de transacciones de escritura aceptadas; 100% de verificaciones básicas superadas|Operación detecta retraso|Tareas no concluyen en el tiempo previsto|Operación anormal planificada|Página de estado y controles operativos|Actualizar comunicación y mantener controles hasta verificación final|100% extensiones comunicadas; 0% datos comprometidos; 100% checks “OK”|No|Status page y control de cambios|Persistir en modo controlado y comunicar extensión hasta terminar pruebas de humo|
|Disponibilidad|Comunicación clara durante incidentes|ESC-CAL-Disponibilidad-0004|Banner/notificación durante incidente|Flujo básico|Mantener informadas a las personas mientras se atiende el incidente|Al declararse el incidente, se emite notificación visible y se actualiza periódicamente el estado hasta el cierre|≥ 95% de las personas informadas; actualizaciones periódicas visibles|Equipo on-call|Declaración de incidente|Operación anormal|Sistema de notificación y página de estado|Publicar notificación y mantener estado actualizado|≥ 95% notificaciones efectivas; ≥ 90% de ciclos de actualización cumplidos|No|Notificación automática desde monitoreo|Gatillar aviso desde la plataforma de monitoreo y sostener actualizaciones programadas|
|Disponibilidad|Transacciones de lectura disponibles durante incidentes|ESC-CAL-Disponibilidad-0005|Modo “solo lectura” temporal|Flujo alterno|Proteger integridad manteniendo lectura disponible|Ante incidente en escritura, el servicio opera en lectura y rechaza modificaciones de forma controlada|≥ 95% de transacciones de lectura exitosas; 0% de transacciones de escritura aceptadas|Monitoreo o usuario|Error en persistencia|Operación degradada|Capa de datos y servicio de aplicación|Habilitar lectura y bloquear escritura hasta cierre del incidente|≥ 95% éxito en lectura; 0% escritura aceptada durante el modo controlado|No|Perfil de solo lectura|Política transaccional de solo lectura activable y reversible por operación|
|Disponibilidad|Reintentos automáticos sin duplicados|ESC-CAL-Disponibilidad-0006|Completar una sola vez ante cortes breves|Flujo básico|Garantizar finalización sin duplicación tras reconexiones breves|El cliente reintenta y el servidor consolida el resultado para una sola ejecución|≥ 99% de transacciones consolidadas sin duplicados; 0% de registros repetidos|Red inestable|Corte breve y reconexión|Operación normal tras reconexión|Cliente con reintentos y servidor idempotente|Reprocesar seguro y devolver un único resultado|≥ 99% transacciones únicas; 0% duplicación|No|Clave de idempotencia y backoff|Identificador único por operación y reintentos exponenciales controlados|
|Disponibilidad|Manejar reintentos fuera de ventana|ESC-CAL-Disponibilidad-0007|Confirmación cuando el reintento expiró|Flujo excepcional|Evitar duplicación por reintentos tardíos|Si el reintento llega fuera de ventana, se registra la situación y se solicita confirmación para continuar|0% de duplicados; 100% de decisiones registradas para reintentos expirados|Reconexión tardía|Reintento fuera de ventana|Operación anormal controlada|Back-end (control de TTL) y capa de presentación|Registrar expiración y solicitar confirmación|0% duplicación; 100% eventos con decisión asociada|No|TTL + confirmación explícita|Expiración de clave/ventana y decisión explícita antes de crear una nueva operación|
|Disponibilidad|Reanudar procesos largos|ESC-CAL-Disponibilidad-0008|Reanudar donde iba el proceso|Flujo alterno|Preservar el progreso de tareas prolongadas|Los procesos de larga duración conservan su estado y se reanudan desde el último punto válido|≥ 99% de procesos reanudados desde último checkpoint; 0% reinicios completos por reconexión|Usuario retoma proceso|Regreso tras interrupción|Operación normal|Trabajador/cola y seguimiento de progreso|Recuperar estado y completar a partir del checkpoint|≥ 99% reanudaciones efectivas; 0% pérdida de progreso|No|Cola persistente y checkpoints|Persistir estado/progreso en almacenaje transaccional y consultar hasta completar|
|Seguridad|Control de acceso por roles|ESC-CAL-Seguridad-0001|Solo registra quien tiene permiso|Flujo básico|Permitir registrar movimientos solo a personas autorizadas.|Una persona con rol adecuado entra a inventario, ve el botón “Registrar movimiento”, lo completa y se guarda. A quien no tenga permiso, ese botón no le aparece. Queda rastro en la bitácora.|Se guarda el movimiento, el stock cambia y aparece el registro en la bitácora; usuarios sin permiso no ven la opción.|Usuario con permisos|Clic en “Registrar movimiento” con datos válidos|Operación normal|App de inventario y base de datos|Guardar el movimiento y dejar rastro|Rápido (< 2 s) y con registro creado|No|Control por roles con Keycloak + Casbin (gratis)|Usamos Keycloak para manejar usuarios y roles y Casbin para definir qué puede hacer cada rol. Son gratuitos, conocidos y evitan pagar servicios externos.|
|Seguridad|Control de acceso por roles|ESC-CAL-Seguridad-0002|Acciones solo en mi bodega/área|Flujo alterno|Evitar que alguien actúe fuera de su ámbito asignado.|Si una persona intenta mover inventario de una bodega que no le corresponde, el sistema bloquea la acción y muestra mensaje claro; también se registra el intento.|No se hace el cambio; el stock no se altera; queda registro del intento con usuario y hora.|Usuario con permisos|Acción sobre bodega/área no asignada|Operación normal|App de inventario y base de datos|Bloquear y avisar|0 cambios indebidos; registro del intento en la bitácora|No|Permisos por ámbito con Keycloak + Casbin|Definimos “a qué bodega pertenece cada usuario” y el sistema solo deja actuar en esa bodega. Elegimos estas herramientas porque son simples de administrar y sin costo.|
|Seguridad|Control de acceso por roles|ESC-CAL-Seguridad-0003|Eliminar solo si estoy autorizado|Flujo básico|Impedir eliminar movimientos a quien no tiene permiso.|Quien no tiene permiso no ve el botón “Eliminar”. Si intenta por enlace directo, se rechaza y se deja registro del intento.|No hay eliminaciones no autorizadas; intentos bloqueados y registrados.|Usuario sin permiso|Intento de eliminar un movimiento|Operación normal|App de inventario y base de datos|Ocultar botón y rechazar accesos directos|0 eliminaciones indebidas; registro del intento|No|Ocultar y bloquear según permisos|Mostramos solo lo que cada rol puede hacer y registramos intentos bloqueados. Es más claro para el usuario y reduce errores.|
|Seguridad|Autenticación fuerte (incluye doble paso cuando aplique)|ESC-CAL-Seguridad-0004|Inicio de sesión con doble paso (2FA)|Flujo básico|Asegurar el acceso pidiendo un código extra.|Después de usuario y contraseña, se pide un código de una app de autenticación (tipo Google Authenticator). Si el código es correcto y vigente, entra; queda registro del inicio.|Se crea la sesión y queda registro del ingreso.|Usuario con 2FA|Código válido de verificación|Operación normal|Sistema de login|Permitir el acceso y registrar el evento|Validación y entrada en pocos segundos|No|2FA con Keycloak (app autenticadora)|Keycloak trae 2FA con apps gratuitas. Es más seguro y no genera costos por SMS o correos.|
|Seguridad|Autenticación fuerte (incluye doble paso cuando aplique)|ESC-CAL-Seguridad-0005|Código 2FA vencido: ofrecer reenviar|Flujo alterno|No permitir entrar con código vencido y dar opción de generar uno nuevo.|Si el código ya venció, se informa y se ofrece botón para generar otro. No se crea sesión hasta usar un código válido.|No hay sesión con código vencido; existe opción para reenviar; queda registro del intento.|Usuario con 2FA|Código vencido|Operación normal|Sistema de login|Mostrar mensaje y ofrecer nuevo código|Resuelve en 1–2 s; sin sesiones inválidas|No|Reenvío simple de código|Usamos el reenvío que trae la herramienta de login para que el usuario siga sin trabas y sin costos extra.|
|Seguridad|Datos cifrados en tránsito|ESC-CAL-Seguridad-0006|Sitio siempre con candado (HTTPS)|Flujo básico|Que toda la navegación sea por conexión segura.|Si alguien entra por “http”, el sistema lo envía a “https” automáticamente. Así nadie puede “husmear” la información en el camino.|Todas las páginas cargan con el candado del navegador; no hay páginas “no seguras”.|Cualquier persona|Uso de una dirección “http”|Operación normal|Navegador y servidor web|Redirigir a https y mantener conexión segura|0 páginas sin candado; redirección inmediata|No|Certificados gratis con Let’s Encrypt|Let’s Encrypt nos da certificados sin costo y se renuevan solos. Es la opción barata y confiable para tener el candado siempre.|
|Seguridad|Contraseñas guardadas de forma segura|ESC-CAL-Seguridad-0007|Sin contraseñas en texto plano|Flujo básico|Evitar guardar contraseñas tal cual.|Cuando alguien crea o cambia su contraseña, el sistema guarda solo una versión encriptada (no la contraseña real). Al iniciar sesión, se compara de forma segura.|En la base solo hay versiones encriptadas; el inicio de sesión funciona normal.|Persona que crea o cambia clave|Enviar nueva contraseña|Operación normal|Sistema de login y base de datos|Guardar solo la versión encriptada|0 contraseñas en texto plano|No|Guardado con Argon2 (recomendado)|Usamos el método recomendado hoy (Argon2) porque es más resistente. Nunca guardamos ni mostramos la contraseña real.|
|Seguridad|Bitácora de accesos y cambios importantes|ESC-CAL-Seguridad-0008|Registro de inicio y cierre de sesión|Flujo básico|Saber quién entra y sale, y cuándo.|Cada inicio/cierre de sesión queda guardado con usuario, fecha y si fue exitoso o fallido. Se puede filtrar por fecha/usuario y descargar.|Registros visibles, filtrables y exportables.|Cualquier persona usuaria|Inicio o cierre de sesión|Operación normal|Módulo de auditoría|Guardar el evento y permitir consulta|Evento visible en pocos segundos; archivo exportable|No|Bitácora + tablero en Metabase|Creamos una tabla de “accesos” y un tablero en Metabase para buscar y exportar fácil. Es gratis y suficiente para nuestro tamaño.|
|Seguridad|Gestión segura de sesiones|ESC-CAL-Seguridad-0009|Cerrar sesión en todos mis dispositivos|Flujo alterno|Poder desconectar todas las sesiones abiertas de una cuenta.|La persona pulsa “Cerrar sesión en todos los dispositivos”. Las demás sesiones dejan de funcionar y pedirán ingresar de nuevo. Queda registro del cierre masivo.|Las demás sesiones se cierran y piden login otra vez; hay registro del evento.|Usuario autenticado|Clic en “Cerrar sesión en todos los dispositivos”|Operación normal|Servicio de sesiones|Invalidar sesiones y confirmar en pantalla|Todo cerrado en < 30 s; registro creado|No|Cierre global con Keycloak|Usamos la opción de cierre global de Keycloak para revocar sesiones con un clic. Es práctico, gratis y rápido de administrar.|
|Rendimiento|Filtrar por categoría + texto + fechas (ESC-CAL-Rendimiento-0002)|Se requiere que el sistema aplique filtros combinados y entregue los resultados dentro del tiempo máximo establecido.|Aplica al mismo tiempo categoría, palabra clave y rango de fechas. La lista debe cargarse completa y sin errores antes del tiempo máximo.|1.5 s|2.5 s||X|
|Rendimiento|Ordenar por popularidad (tie-break estable) (ESC-CAL-Rendimiento-0003)|Se requiere que el sistema ordene los resultados de forma estable y responda dentro del tiempo máximo establecido.|Ordena por “popularidad” y navega varias páginas. El orden no debe cambiar de forma extraña entre páginas y cada carga debe ocurrir dentro del tiempo máximo.|1.6 s|2.2 s||X|
|Rendimiento|Confirmar pedido (transacción breve) (ESC-CAL-Rendimiento-0004)|Se requiere que el sistema confirme el pedido y muestre la confirmación dentro del tiempo máximo establecido manteniendo la interfaz usable.|Crea un pedido sencillo y confirma. Debes ver la confirmación y poder seguir usando la pantalla sin bloqueos antes del tiempo máximo.|1.0 s|1.5 s||X|
|Rendimiento|Validación inmediata en formulario (cliente) (ESC-CAL-Rendimiento-0005)|Se requiere que el sistema muestre los mensajes de validación del formulario dentro del tiempo máximo establecido.|Deja campos obligatorios vacíos o con formato inválido y presiona “Confirmar”. Los mensajes deben aparecer de inmediato sin enviar la información.|0.3 s|0.3 s||X|
|Rendimiento|Inventario visible con red lenta – fallback a polling (ESC-CAL-Rendimiento-0006)|Se requiere que el sistema actualice la vista de inventario dentro del tiempo máximo establecido incluso con red lenta o inestable.|Simula una red inestable o desconecta el canal en tiempo real. La pantalla debe mostrar que está “actualizando” y reflejar los cambios automáticamente o con un botón dentro del tiempo máximo.|15 s|20 s||X|
|Rendimiento|Confirmación con verificación de stock (evitar sobreventa) (ESC-CAL-Rendimiento-0007)|Se requiere que el sistema verifique la disponibilidad y responda dentro del tiempo máximo establecido antes de confirmar la operación.|Intenta confirmar con una cantidad mayor a la disponible. El sistema debe mostrar la cantidad real disponible y permitir ajustar sin confirmar en negativo dentro del tiempo máximo.|1.2 s|1.8 s||X|

#### Hoja: 4. Restricciones Funcionales

(No se encontró imagen asociada)

|Identificador|Tipo de funcionalidad crítica|Tipo especificación|Descripción|Nombre táctica|Descripción estrategia|
|---|---|---|---|---|---|
|RES-FUN-0001|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema registre un pedido como documento único de venta con trazabilidad y que no permita duplicados por reintentos o doble clic.|Idempotencia|Implementar validaciones en formularios y lógica de negocio que eviten pedidos duplicados. Esto garantiza consistencia en los registros, reduce reprocesos y permite mantener la trazabilidad completa del pedido. Al validar claves únicas en cada creación se asegura integridad y confiabilidad en la operación.|
|RES-FUN-0002|Reto técnico|Requerimiento funcional|Se requiere que el sistema reserve el stock al crear o editar un pedido por un tiempo límite definido; si el pedido no se paga dentro de ese tiempo, la reserva debe vencer y el stock volver a estar disponible.|Caché de consultas y datos|El uso de una capa de gestión de reservas con tiempos de expiración permite mantener el inventario actualizado en tiempo real. Esta táctica libera stock automáticamente cuando se cumple la fecha límite, evitando sobreventa y bloqueos innecesarios, además de optimizar las consultas al sistema de inventario.|
|RES-FUN-0003|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema bloquee precios por debajo del precio mínimo de venta por producto; solo un Administrador puede autorizar la excepción dejando motivo.|Validaciones en formularios|Las validaciones en formularios permiten aplicar reglas de negocio en tiempo real sobre los precios. Con esto se protege el margen de la empresa, evitando ventas bajo costo, y se garantiza que cualquier excepción quede registrada con motivo y usuario autorizado, manteniendo control y trazabilidad.|
|RES-FUN-0004|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema calcule y muestre totales confiables: subtotal por línea, impuestos por línea y total general, aplicando la política de redondeo definida.|Generación de reportes|El cálculo de totales con reglas claras y snapshot de valores permite mostrar información transparente al usuario y facilita la auditoría posterior. Esta táctica asegura precisión en los montos, coherencia con las políticas de impuestos y una presentación clara que respalda la toma de decisiones comerciales.|
|RES-FUN-0005|Reto técnico|Requerimiento funcional|Se requiere que el sistema procese el pedido únicamente cuando el pago registrado cubra el total y que, al procesar, consolide la venta sin duplicar operaciones.|API Gateway|Un API Gateway permite orquestar las validaciones necesarias antes de procesar un pedido, asegurando que solo se confirmen los que cumplen condiciones de pago. Además, centraliza la lógica de control de estados, evita operaciones duplicadas y garantiza la integración segura con el módulo de inventario.|
|RES-FUN-0008|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema detecte y marque productos con stock bajo usando un umbral por producto acorde a su rotación.|Generación de reportes|Un reporte de stock bajo con indicadores visuales facilita identificar productos críticos antes de que se agoten. Esta táctica ayuda a planificar compras con anticipación y evita la pérdida de ventas por falta de inventario disponible.|
|RES-FUN-0009|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema permita generar ajustes de inventario (entradas o salidas) con motivo y trazabilidad, afectando el stock disponible.|Data Base|Al registrar ajustes directamente en la base de datos con trazabilidad completa, se asegura que cada cambio quede respaldado con usuario, motivo y fecha. Esta táctica brinda seguridad en las operaciones sensibles y facilita auditorías posteriores.|
|RES-FUN-0010|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema registre recepciones de compras para incrementar el stock disponible y vincularlo con la compra y el proveedor.|Block Storage|Registrar recepciones y almacenarlas como movimientos en un sistema de almacenamiento confiable asegura que el inventario disponible refleje la realidad física. Esta táctica evita errores de conteo y mantiene el vínculo entre compras, proveedor y stock.|
|RES-FUN-0012|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema controle acciones por rol (asesor, bodeguero, contador, administrador) y habilite aprobaciones especiales según permisos.|Servicio de autenticación externa|El uso de un servicio de autenticación y control de roles centraliza la gestión de permisos. Esta táctica garantiza que cada acción sensible esté restringida a usuarios autorizados, previniendo fraudes internos y mejorando la seguridad general del sistema.|
|RES-FUN-0013|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema registre en una bitácora los cambios relevantes con quién, cuándo, qué entidad y los valores antes y después.|Message Catalog|Un catálogo de mensajes estructurado permite registrar de manera uniforme las operaciones críticas del sistema. Esta táctica garantiza trazabilidad completa, facilita búsquedas y soporta revisiones de auditoría y cumplimiento normativo.|
|RES-FUN-0015|Impacto o promesa de valor|Requerimiento funcional|Se requiere que el sistema reponga productos por garantía y mantenga el inventario devuelto marcado y aislado como “garantía/defectuoso” hasta su disposición.|Baúl de llaves|Un baúl de llaves lógico asegura que los productos devueltos por garantía se ubiquen en un espacio aislado del inventario vendible. Esta táctica mantiene control sobre los artículos defectuosos y evita que regresen al flujo de ventas sin pasar por revisión o descarte.|

#### Hoja: 5. Restricciones Técnicas Impue

(No se encontró imagen asociada)

|Tipo|Restricción|Justificación|
|---|---|---|
|Lineamientos metodológicos|Se debe utilizar como metodología de desarrollo Scrum.|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?||||No se tienen restricciones impuestas por el cliente.|
|Lineamientos tecnológicos|La primera opción para el despliegue de productos construídos para la nube debe ser el hyperscaler AWS,|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos tecnológicos|La base de datos relacional que debe ser utilizada dentro de la organización deberá ser PostgreSQL|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos tecnológicos|El framework de desarrollo de Front End de aplicaciones web deberá ser NextJS.|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos tecnológicos|Todo producto deberá visionarse de forma tal que pueda ser adoptado con arquitectura orientada a microservicios.|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos metodológicos|La metodología de desarrollo utilizada deberá ser eXtreme Programming.|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos regulatorios|Se deberá asegurar el cumplimiento de la ley de protección de datos de Colombia (Ley 1581 de 2012)|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos metodológicos|Se deberá adoptar un estilo arquitectónico basado en arquitecturas limpias (Clean Architecture)|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Lineamientos metodológicos|Se deberán adoptar todas las prácticas de DevOps que posee la organización de TI para una correcta entrega final del servicio|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|
|Humanos|Se deberá proceder a capacitar al equipo de desarrollo en la plataforma tecnológica seleccionada, con el fin de asegurar que se cuenten con las habilidades técnicas necesarias para sacar adelante el proyecto.|¿Qué beneficio le trae al cliente que cumplamos con esta restricción específicamente para el proyecto que estamos llevando a cabo?|

#### Hoja: 6. Restricciones Técnicas Adopt

(No se encontró imagen asociada)

|Tipo|Restricción|Justificación|
|---|---|---|
|Diseño|Se debe propender por la aplicación de prácticas basadas en Clean Architecture.|Beneficia al cliente porque separa el núcleo del negocio (ventas, pedidos, inventario) de la UI y la persistencia, facilitando cambios sin rehacer reglas y reduciendo retrabajo y costos de evolución.|
|Implementación|Se debe propender por la aplicación de prácticas relacionadas con Clean Code.|Beneficia al cliente con menos defectos y menor tiempo de soporte: código legible acelera el onboarding del equipo y baja el costo de mantenimiento del sistema.|
|Diseño|Se debe propender por la aplicación de patrones de diseño que promuevan bajo acoplamiento y alta cohesión.|Permite que los cambios (por ejemplo en precios o reservas) afecten módulos puntuales, haciendo el sistema más extensible y estable para el negocio.|
|Implementación|Se debe propender por la adopción de prácticas de DevOps con integración continua y entrega continua simple.|Entregas pequeñas y frecuentes detectan fallos temprano y permiten mostrar valor en cada iteración, con despliegues más seguros para el cliente.|
|Metodológico|Se debe propender por la adopción de metodologías ágiles ligeras (Scrum + prácticas XP seleccionadas).|Iteraciones cortas con feedback del cliente priorizan valor real (MVP → mejoras), ajustando alcance según necesidades del negocio sin burocracia.|
|Implementación/Operación|Se debe propender por aplicar los 12 factores de aplicación de forma selectiva (configuración por entorno, dependencias declaradas, logs centralizables).|Facilita mover el sistema entre desarrollo/pruebas/producción sin sorpresas y mejora la confiabilidad operativa con bajo costo para el proyecto.|
|Diseño|Se debe propender por la adopción de bloques de construcción reutilizables (componentes UI y módulos de dominio).|Acelera el desarrollo y mantiene consistencia: reutilizar tablas, formularios y módulos de catálogo/ventas reduce tiempos y errores.|
|Metodológico|Se debe propender por documentación mínima y viva (README, decisiones de arquitectura breves y especificación de API).|Garantiza continuidad del proyecto y soporte: cualquier integrante entiende cómo ejecutar, desplegar y usar la API, reduciendo dependencia de personas.|

#### Hoja: 7. Restricciones de negocio

(No se encontró imagen asociada)

|Tipo|Restricción|Importancia para el proyecto|Riesgo|Plan de acción|
|---|---|---|---|---|
|Humano|Se debe asegurar que exista Product Owner (PO) titular y suplente con poder de decisión y un SLA de respuesta ≤ 48 h para definiciones clave.|Crítica – sin decisiones a tiempo, el proyecto se frena.|Retraso del proyecto; reprocesos; fracaso del proyecto.|Nombrar PO y suplente con acceso a backlog y documentación; calendario quincenal de decisiones; tablero de pendientes con vencimientos; escalamiento si no se cumple el SLA.|
|Humano|El cliente debe garantizar la participación de expertos de negocio (ventas, compras, inventario, finanzas) en refinamiento y UAT de historias críticas.|Alta – alinea con operación real y detecta fallas temprano.|Funciones mal definidas; baja adopción; salida con defectos.|Reunión semanal por rol; lista de asistentes obligatorios; criterios de aceptación escritos; firma simple por historia crítica.|
|Humano|Se debe asegurar disponibilidad del PO para sesiones fijas inamovibles; de no poder asistir, debe delegar a alguien con decisión informada.|Alta – sin PO presente, las definiciones se dilatan.|Retraso del proyecto; reprocesos.|Agenda fija (2 slots/semana); delegado registrado; minuta con decisiones; confirmación asíncrona en 24 h.|
|Humano|Se debe impartir capacitación por rol y entregar un manual corto de operación.|Alta – reduce errores y dependencia del equipo técnico.|Errores operativos; soporte constante.|Taller de 4 h por rol; sandbox de práctica; checklist de cierre diario; mini evaluación de comprensión.|
|Humano|Se debe instaurar un comité de gobierno de datos y reportes con dueños por métrica (margen, costos, ventas).|Alta – evita reportes contradictorios y malas decisiones.|Decisiones erróneas; pérdida de control.|Reunión mensual; reconciliar margen vs compras; cambios de consultas vía RFC; bitácora de métricas.|
|Humano|Con un equipo de desarrollo pequeño (3 devs), se debe priorizar el alcance crítico y limitar el trabajo en paralelo (WIP).|Alta – capacidad limitada impacta tiempos y calidad.|Retraso del proyecto; deuda técnica; fracaso parcial.|Backlog priorizado; WIP máximo por rol/equipo; sprints realistas; foco en funcionalidades críticas.|
|Humano|El equipo de desarrollo debe recibir entrenamiento básico en seguridad de la información y buenas prácticas.|Alta – protege datos y reputación.|Retraso por fallos de seguridad; incidentes; pérdida de confianza.|Capacitación inicial (OWASP básico, credenciales, datos personales); checklist de seguridad en PR; revisión mensual.|
|Humano|Se deben asignar dueños de datos maestros (catálogo, listas de precio, impuestos) responsables de su calidad.|Alta – catálogos sanos evitan errores de venta y costos.|Go-live fallido; márgenes incorrectos.|Nombrar dueños; doble revisión de cambios; ventanas de actualización; plan de migración y verificación.|
|Proceso|Se debe reservar stock al registrar el pedido con una fecha límite de pago; si no se paga, el sistema cancela y libera reservas.|Alta – evita inventario atrapado y sobreventa.|Stock bloqueado; pérdida de ventas.|TTL de reserva por pedido; job de vencimiento; aviso 6 h antes al asesor; auditoría de cancelación.|
|Proceso|Se deben gestionar devoluciones por garantía con reglas claras: ventana de tiempo, no exceder lo vendido, motivo y evidencias.|Alta – controla costos y da transparencia.|Costos descontrolados; fraude; pérdida de confianza.|Política visible en el sistema; validaciones automáticas; motivo obligatorio; aprobación para excepciones.|
|Proceso|Se deben administrar costos de compra con vigencias (una sola activa) y doble revisión antes de aplicar cambios.|Alta – mantiene márgenes y precios sanos.|Márgenes distorsionados; precios incoherentes.|Registrar vigencias inicio/fin; constraint sin traslape; revisión compras+finanzas; reporte de impacto.|
|Proceso|Se debe registrar en bitácora las operaciones sensibles (precios, costos, inventario, pedidos).|Alta – trazabilidad y seguridad.|Sin rastro de cambios; abuso interno; imposibilidad de auditoría.|Bitácora “solo agregar”, retención ≥ 90 días; alertas por cambios fuera de política; revisión quincenal.|
|Proceso|Se debe aplicar control de precio mínimo por producto; vender bajo el piso solo con autorización de Administrador y motivo.|Crítica – protege margen y sostenibilidad.|Margen negativo; fuga de valor; malas prácticas comerciales.|Validación en servidor y UI; flujo de autorización con motivo; registro de overrides; reporte de ventas bajo piso.|
|Proceso|Ante procesos poco definidos, se debe trabajar de forma incremental con validación frecuente del cliente.|Alta – reduce reprocesos y alinea expectativas.|Reproceso; direcciones cambiantes.|Historias pequeñas; demo quincenal; feedback documentado; backlog priorizado continuamente.|
|Proceso|Se debe co-diseñar con expertos de negocio; TI no define solo los procesos.|Alta – asegura alineación con realidad operativa.|Funcionalidades inútiles; baja adopción.|Talleres con expertos; decisiones documentadas; “Definition of Ready” para pasar a desarrollo; validación por área usuaria.|
|Presupuesto|El proyecto debe ceñirse al presupuesto definido (p. ej., 30M COP) que cubre desarrollo, implementación, capacitación, licencias y servidores.|Alta – delimita el alcance viable.|Fracaso del proyecto por sobrecostos.|Desglose detallado de gastos; control mensual; ajuste de backlog según disponibilidad; priorizar funcionalidades críticas.|
|Presupuesto|El cliente desembolsa recursos por hitos; la incertidumbre de definición puede poner en riesgo pagos y avance.|Alta – condiciona continuidad del proyecto.|Retraso del proyecto; fracaso por falta de recursos.|Definir hitos claros; aplicar metodologías ágiles; validar avances frecuentes; plan financiero faseado; documentación transparente.|

#### Hoja: Bloques de construcción

(No se encontró imagen asociada)

|Componente|Justificación|
|---|---|
|Data Base|Este componente es esencial porque constituye el corazón transaccional de VapoManager. No es solo un lugar donde se guardan datos, sino el encargado de garantizar que las operaciones críticas del negocio —como la creación de pedidos, las reservas con fecha de vencimiento, los ajustes de inventario y la bitácora de cambios— se registren de forma confiable, íntegra y consistente. Una base de datos bien diseñada asegura que no haya duplicados, que las reglas de negocio (como piso de precio o límite de devoluciones) se cumplan automáticamente mediante constraints e índices, y que siempre exista un respaldo en caso de fallas. En pocas palabras, la base de datos es lo que asegura que cada operación en el sistema tenga trazabilidad, confiabilidad y permanencia en el tiempo, lo cual es imprescindible para la continuidad del negocio.|
|API Gateway|Este componente es clave porque funciona como la puerta de entrada centralizada a todos los servicios de VapoManager. No se limita a recibir solicitudes, sino que garantiza que cada interacción con el sistema pase por un control unificado donde se aplican reglas críticas: autenticación y autorización de usuarios, validaciones de negocio antes de procesar un pedido (por ejemplo, que el pago cubra el total), control de idempotencia para evitar que se creen registros duplicados en caso de reintentos, y límites de uso (rate limiting) para proteger al sistema de abusos. Además, al concentrar y gobernar el tráfico, el API Gateway facilita la integración segura entre los distintos módulos —como pedidos, inventario y reportes—, asegurando que las operaciones sigan un flujo consistente, confiable y escalable. En pocas palabras, es el “guardián del sistema”, que protege la lógica interna y mantiene ordenado el acceso a las funcionalidades críticas de VapoManager.|
|Identity and Access Management|Este componente es clave porque garantiza la seguridad y el control en las operaciones críticas de VapoManager. Su función principal es administrar identidades, roles y permisos, asegurando que solo los usuarios autorizados puedan ejecutar acciones sensibles como vender por debajo del precio mínimo permitido, reabrir o cancelar pedidos, o realizar ajustes de inventario. Además de la autenticación centralizada, el IAM registra quién, cuándo y por qué se autorizó cada excepción, generando trazabilidad completa de las decisiones. Esto no solo reduce el riesgo de fraudes y accesos indebidos, sino que también ayuda a cumplir políticas internas de control, auditoría y normativa de seguridad. En resumen, es el componente que protege el “quién puede hacer qué” dentro del sistema, garantizando que las operaciones se ejecuten bajo reglas claras y verificables.||COLOCAR LOS PROTOCOLOS|
|Monitoring Platform|Este componente es esencial porque asegura la confiabilidad operativa de VapoManager en un entorno de producción. Su función principal es supervisar en tiempo real la salud del sistema, abarcando disponibilidad, tiempos de respuesta y errores en los diferentes módulos. También controla la ejecución de jobs críticos, como el vencimiento automático de reservas, generando alertas inmediatas en caso de fallos o anomalías. Gracias a los tableros centralizados y las métricas unificadas, el equipo puede reaccionar de manera rápida, prevenir que el inventario quede bloqueado por procesos detenidos y sostener niveles de servicio estables y predecibles. En resumen, este bloque actúa como el “centro de control” del sistema: sin él, podríamos detectar problemas demasiado tarde y perder continuidad en las operaciones.|tambien aparte como capa aparte|Tener en cuneta componente logicos como el frontend el backend y mirar en la imagen|Mirar bien los tres bloques que estan con api gateway van es con el frontend|El usuario va al CDN y el mismo CDN mira las reglas para ver si sí se puede ingresasr o no y si no a iniciado sesion va al identity and acces managment y cuando inicia sesion vuelve y lo manda al CDN|
|Key Vault|Este componente es esencial porque se encarga de proteger la información más sensible de VapoManager: las credenciales, llaves de cifrado, certificados y tokens de servicios externos. Su función es almacenarlos de forma cifrada, controlar quién puede acceder a ellos y permitir su rotación periódica sin necesidad de modificar el código. De esta manera evitamos prácticas inseguras como dejar contraseñas o llaves en archivos de configuración, repositorios o variables expuestas, lo que reduce drásticamente el riesgo de accesos indebidos y vulnerabilidades. Además, con un manejo centralizado y auditable, el sistema cumple mejores estándares de seguridad y está preparado para superar revisiones o auditorías sin inconvenientes. En resumen, el Key Vault es la “caja fuerte digital” que garantiza que solo los servicios y usuarios autorizados puedan acceder a los secretos críticos del sistema.|
|Parameter Catalog|Este componente es clave porque permite que VapoManager sea gobernable y flexible sin necesidad de realizar despliegues cada vez que cambian ciertas políticas. Su función es centralizar parámetros operativos como el tiempo de expiración de las reservas, la ventana de devoluciones por garantía, la regla de redondeo aplicada a los totales y el umbral global de stock bajo. Al estar en un catálogo central, estos valores pueden modificarse de manera controlada y con registro de auditoría, asegurando coherencia entre todos los servicios que los utilizan. De esta forma, la empresa puede ajustar reglas de negocio en minutos, sin interrumpir la operación ni afectar la estabilidad del sistema. En resumen, el Parameter Catalog convierte políticas cambiantes en configuraciones seguras y trazables, manteniendo un balance entre flexibilidad y control.|
|Email Notification Gateway|Este componente es esencial porque asegura que la comunicación de VapoManager con clientes y responsables sea oportuna, confiable y medible. Su función es encargarse de la entrega de correos transaccionales críticos, como el aviso previo al vencimiento de una reserva, la confirmación o cancelación de pedidos y las alertas de stock bajo. Al centralizar el envío en una pasarela especializada, desacoplamos la aplicación del uso directo de servidores SMTP, lo que aumenta la confiabilidad y simplifica la gestión. Además, ofrece plantillas predefinidas y métricas de entrega que permiten monitorear la efectividad de las notificaciones y garantizar que los mensajes realmente lleguen. En pocas palabras, este bloque convierte las alertas del sistema en comunicaciones claras y automáticas que refuerzan la confianza del cliente y reducen la carga operativa interna.|
|Blob Storage|Este componente es clave porque resuelve una limitación técnica y de costos que tendríamos si intentáramos guardar los archivos directamente en la base de datos o en el mismo servidor de la aplicación. Una base de datos está optimizada para manejar datos estructurados (campos, registros, índices), no archivos binarios grandes; si se usan para almacenar evidencias o reportes, se degrada el rendimiento de consultas, se encarecen los respaldos y se obliga a mover gigas de información en cada réplica o copia de seguridad. También es indispensable porque permite almacemnar datos estaticos, datos que no cambian, me da un analisis del la cantidad de almacenamiento que van a usar los datos, también ayuda cuando se necesite comprimir. 
Por otro lado, almacenar los archivos dentro del servidor de la aplicación genera problemas de escalabilidad y disponibilidad, ya que cada réplica tendría que cargar con esos archivos y se complica garantizar consistencia entre entornos.|
|Message Catalog|Este componente es esencial porque asegura una comunicación clara, uniforme y controlada dentro de VapoManager. Su función no se limita a mostrar textos, sino a centralizar todos los mensajes que la aplicación presenta en la UI o expone por API: errores de validación, advertencias, confirmaciones y avisos clave como “precio por debajo del piso” o “stock insuficiente”. Al estar centralizados en un catálogo, los mensajes dejan de depender del código disperso y pasan a ser gestionables y auditables.|
|Job Scheduler / Workers|Este componente es clave porque permite ejecutar procesos que no deben depender directamente del ciclo de petición/respuesta del usuario. Su función es orquestar y automatizar tareas críticas que se ejecutan en segundo plano, como cancelar pedidos que vencieron sin pago y liberar el stock reservado, enviar notificaciones previas al vencimiento de una reserva, generar exportes en PDF o Excel, y recalcular costos de productos por lotes. Al separar estas operaciones del flujo principal de la aplicación, logramos que la experiencia del usuario sea mucho más ágil, ya que no necesita esperar a que se completen procesos pesados o programados. Además, este bloque garantiza que tareas repetitivas o críticas se ejecuten de manera confiable y puntual, sosteniendo la continuidad del negocio sin depender de la intervención manual. En resumen, el Job Scheduler / Workers es el “motor automático” que asegura que las reglas de negocio se cumplan en los tiempos definidos, manteniendo el sistema ordenado y eficiente.|message broker-> tener en cuenta que el job scheluder va conectado con el backend|
|Cache de datos (Redis)|Este componente es esencial porque acelera las operaciones de lectura frecuentes en VapoManager, evitando que cada consulta tenga que ir directamente a la base de datos. Su función principal es almacenar temporalmente en memoria información de uso repetitivo como el catálogo de productos, parámetros globales y banderas de stock bajo, además de contadores operativos. Gracias al uso de un TTL (time to live), los datos se mantienen actualizados sin generar inconsistencias.|como bloque de construccion es distribuidda (permitir tener en caliente la info necesitada por muchos clientes)- si yo la creo es local- tener en cuenta que en aps reactivas las cosas son locales no distribuidos|
|Container Runtime (Docker)|Este componente es clave porque garantiza que las aplicaciones de VapoManager se ejecuten de forma predecible en cualquier entorno. Su función es empaquetar el backend, los jobs y los workers junto con todas sus dependencias dentro de contenedores, de modo que el mismo build funcione exactamente igual en desarrollo, pruebas y producción. Esto elimina el clásico problema de “en mi máquina sí funciona” al estandarizar la forma en que se despliega el software. Además, Docker permite escalar fácilmente el sistema creando réplicas de los servicios según la demanda, aplicar parches de seguridad de forma ágil y aislar procesos para reducir riesgos. En resumen, es la base que asegura consistencia, portabilidad y eficiencia en la operación del sistema, haciendo que VapoManager pueda crecer y mantenerse sin fricciones técnicas.|Un solo contenedor de todo el bacckend asi como esta en la imagen|
|CI/CD Pipeline|Este componente es esencial para entregar cambios con calidad y velocidad. Su función es automatizar compilaciones, pruebas y despliegues con trazabilidad (quién/qué versión), puertas de calidad y rollback rápido. Con esta disciplina logramos reducir errores humanos, acortar tiempos de salida y mantener estables las funcionalidades críticas de VapoManager.|no al backend si no aparte|
|WAF|Este componente es esencial para blindar VapoManager frente a amenazas en la capa de aplicación, ya que filtra y monitorea el tráfico HTTP/S bloqueando patrones maliciosos (SQLi, XSS, CSRF, bots) antes de llegar a la app, protegiendo flujos sensibles como precios, pedidos y adjuntos. Se integra con TLS (Transport Layer Security), protocolo que cifra la comunicación cliente-servidor garantizando confidencialidad, integridad y autenticidad; el WAF puede actuar como punto de terminación TLS, descifrando el tráfico, inspeccionándolo y reenviándolo seguro a la aplicación. Sin este bloque, la plataforma quedaría expuesta a ataques y robo de datos, comprometiendo la confianza y estabilidad del sistema, mientras que con WAF y TLS logramos seguridad integral y un crecimiento confiable y sostenible.|

## Documentación Alternativa de Solución

#### Hoja: Arquitectura de referencia

#### Figura: Arquitectura de referencia
![Arquitectura de referencia](documentos/imagenes/arquitectura-referencia.png "Figura: Vista de la arquitectura de referencia")

(Hoja vacía)

#### Hoja: Arquetipo de referencia

#### Figura: Arquetipo de referencia
![Arquetipo de referencia](documentos/imagenes/arquetipoReferencia.png "Figura: Arquetipo de referencia propuesto")

(Hoja vacía)

#### Hoja: AlternativaSoluciónSeleccionada

(No se encontró imagen asociada)

|Componente|Tipo componente|Descripción|Justificación|¿Es un bloque de construcción?|Tipo Componente Construcción|
|---|---|---|---|---|---|
|Data Base|Componente adoptado|Ver descripción|La base de datos es el corazón transaccional: registra pedidos, reservas, ajustes e historial con integridad y consistencia. Ofrece transacciones fiables, reglas y restricciones que hacen cumplir las políticas del negocio y mantienen trazabilidad con copias de seguridad. Nos sirve porque garantiza continuidad operativa con un costo bajo y, si se requiere, con administración simplificada en la nube.|SI|Genérico|
|API Gateway|Componente adoptado|Ver descripción|Actúa como entrada única a todos los servicios: centraliza autenticación y autorización, evita duplicados con idempotencia, aplica límites de uso y valida solicitudes antes de llegar a la lógica del negocio. Ofrece gobierno y visibilidad del tráfico, lo que ordena y protege el sistema. Nos sirve porque quita tareas transversales del servidor principal y mantiene un acceso seguro y consistente.|Si|Genérico|
|Identity and Access Management|Componente adoptado|Ver descripción|Administra inicios de sesión, roles y permisos con registro de quién autorizó cada acción sensible. Ofrece flujos de autenticación modernos y auditoría integrada. Nos sirve porque reduce riesgos y fraudes, a la vez que deja muy claro “quién puede hacer qué” dentro del sistema.|Si|Genérico|
|Monitoring Platform|Componente adoptado|Ver descripción|Supervisa salud, tiempos de respuesta y errores en tiempo real, y alerta cuando fallan tareas críticas como el vencimiento de reservas. Ofrece tableros y trazas de extremo a extremo para encontrar problemas con rapidez. Nos sirve como centro de control para mantener niveles de servicio estables.|Si|Genérico|
|Key Vault|Componente adoptado|Ver descripción|Protege credenciales, llaves, certificados y claves de servicios externos con cifrado, control de acceso y rotación. Ofrece registro centralizado para auditorías. Nos sirve como “caja fuerte digital”, evitando credenciales en el código y disminuyendo el riesgo de accesos indebidos.|Si|Genérico|
|Parameter Catalog|Componente adoptado|Ver descripción|Centraliza configuraciones operativas, como tiempos de vencimiento de reservas, ventanas de devolución, reglas de redondeo y umbrales de inventario bajo. Ofrece cambios controlados con registro y memoria intermedia para responder rápido. Nos sirve para ajustar políticas sin volver a desplegar y mantener coherencia entre servicios.|Si|Genérico|
|Email Notification Gateway|Componente adoptado|Ver descripción|Gestiona el envío de mensajes transaccionales como avisos de vencimiento, confirmaciones y alertas de inventario. Ofrece plantillas y métricas de entrega para comprobar que los mensajes llegan. Nos sirve porque desacopla el envío de correo y hace la comunicación confiable y medible.|Si|Genérico|
|Blob Storage|Componente adoptado|Ver descripción|Guarda archivos y contenido estático fuera del servidor y de la base de datos, evitando que las consultas se vuelvan lentas y que las copias de seguridad crezcan en exceso. Ofrece alta durabilidad, versiones y distribución rápida por la red de entrega de contenido. Nos sirve para escalar a bajo costo y mantener buen rendimiento.|Si|Genérico|
|Message Catalog|Componente adoptado|Ver descripción|Centraliza textos de la interfaz y respuestas de la programación, con control de versiones y opción de varios idiomas. Ofrece consistencia y edición sin tocar el código del servidor. Nos sirve para mantener una comunicación uniforme y auditable en toda la plataforma.|Si|Genérico|
|Cache de datos (Redis)|Componente adoptado|Ver descripción|Este componente es esencial porque acelera las operaciones de lectura frecuentes en VapoManager, evitando que cada consulta tenga que ir directamente a la base de datos. Su función principal es almacenar temporalmente en memoria información de uso repetitivo como el catálogo de productos, parámetros globales y banderas de stock bajo, además de contadores operativos. Gracias al uso de un TTL (time to live), los datos se mantienen actualizados sin generar inconsistencias.|Si|Genérico|
|Container Runtime (Docker)|Componente adoptado|Ver descripción|Este componente es clave porque garantiza que las aplicaciones de VapoManager se ejecuten de forma predecible en cualquier entorno. Su función es empaquetar el backend, los jobs y los workers junto con todas sus dependencias dentro de contenedores, de modo que el mismo build funcione exactamente igual en desarrollo, pruebas y producción. Esto elimina el clásico problema de “en mi máquina sí funciona” al estandarizar la forma en que se despliega el software. Además, Docker permite escalar fácilmente el sistema creando réplicas de los servicios según la demanda, aplicar parches de seguridad de forma ágil y aislar procesos para reducir riesgos. En resumen, es la base que asegura consistencia, portabilidad y eficiencia en la operación del sistema, haciendo que VapoManager pueda crecer y mantenerse sin fricciones técnicas.|SI|Genérico|
|CI/CD Pipeline|Componente adoptado|Ver descripción|Este componente es esencial para entregar cambios con calidad y velocidad. Su función es automatizar compilaciones, pruebas y despliegues con trazabilidad (quién/qué versión), puertas de calidad y rollback rápido. Con esta disciplina logramos reducir errores humanos, acortar tiempos de salida y mantener estables las funcionalidades críticas de VapoManager.|SI|Genérico|
|WAF|Componente adoptado|Ver descripción|Este componente es esencial para blindar VapoManager frente a amenazas en la capa de aplicación, ya que filtra y monitorea el tráfico HTTP/S bloqueando patrones maliciosos (SQLi, XSS, CSRF, bots) antes de llegar a la app, protegiendo flujos sensibles como precios, pedidos y adjuntos. Se integra con TLS (Transport Layer Security), protocolo que cifra la comunicación cliente-servidor garantizando confidencialidad, integridad y autenticidad; el WAF puede actuar como punto de terminación TLS, descifrando el tráfico, inspeccionándolo y reenviándolo seguro a la aplicación. Sin este bloque, la plataforma quedaría expuesta a ataques y robo de datos, comprometiendo la confianza y estabilidad del sistema, mientras que con WAF y TLS logramos seguridad integral y un crecimiento confiable y sostenible.|SI|Genérico|

#### Hoja: BloquesConstrucciónAdoptados

(No se encontró imagen asociada)

|Componente|¿Componente de Pago?|Fabricante|Producto|Versión|Protocolo de comunicación|Justificación|Tipo Bloque Construcción|
|---|---|---|---|---|---|---|---|
|CDN|NO|AWS|Amazon CloudFront|Latest|https|Proporciona distribución de contenido global para que el frontend se cargue desde el punto más cercano al usuario. Es bueno porque reduce latencia y picos de carga sin que administremos servidores, y se integra perfecto con S3 y certificados TLS de AWS. Para nuestro tamaño, el costo es muy bajo gracias al modelo por uso y al free tier, así que ganamos rendimiento sin subir el gasto.|Genérico|
|WAF|NO|Cloudflare, Inc.|Cloudflare WAF|Latest|https|Cloudflare WAF es una excelente opción porque ofrece una solución de seguridad robusta con una implementación sencilla y costos accesibles. Su enfoque basado en la nube permite proteger aplicaciones web sin necesidad de contar con un equipo técnico especializado, lo que lo convierte en una alternativa eficiente y práctica para mejorar la seguridad en línea.|Genérico|
|Identity and Access Management|NO|Okta|Auth0|Latest|https|Utilizar un servicio externo para la autenticación con usuario y contraseña garantiza una implementación segura y eficiente sin necesidad de desarrollar y mantener un sistema propio. Estos servicios ya incluyen cifrado, protección contra ataques y buenas prácticas de seguridad, reduciendo los riesgos de vulnerabilidades. Además, permiten escalar sin complicaciones y ahorran tiempo de desarrollo, permitiéndonos enfocarnos en otras funcionalidades clave del proyecto.|Genérico|
|Block Storage|NO|AWS|AWS S3|Latest|https|AWS S3 es un servicio diseñado para almacenamiento estático, proporcionando una solución escalable y duradera para guardar archivos, copias de seguridad y contenido web. Su arquitectura distribuida garantiza alta disponibilidad, y su integración con otras herramientas de AWS facilita la gestión automatizada de datos.|Genérico|
|API Gateway|NO|Kong Inc.|Spring boot|Latest|https|Proporciona puerta de entrada con validación de JWT, rate-limiting, transformación de cabeceras y trazas OTel. Es bueno porque separa seguridad y gobierno del código del backend, permitiendo políticas consistentes y auditable en el borde. En nuestro contexto, al ser open source y correr en contenedor, ofrece control y cero licencias.|Genérico|
|Container Management|NO|Docker / Render|Docker Engine + Render (PaaS)|Latest|https|Docker proporciona empaquetado reproducible; Render proporciona despliegues con TLS, health checks y rollbacks sin administrar servidores. Es bueno porque reduce la complejidad de operaciones: hacemos git push y Render se encarga del resto. Para VapoManager es la vía más rápida y económica de pasar de CI a producción con fiabilidad.|Genérico|
|Service Mesh|NO|Kong Inc.|Kuma (Kong Mesh)|Latest|https|Proporciona mTLS entre servicios, retiros, circuit-breakers y métricas L7 sin tocar el código de la app. Es bueno porque estandariza resiliencia y seguridad interna si el sistema crece a varios microservicios. Para nuestro tamaño se puede dejar opcional, y al ser OSS no añade coste cuando lo activemos.|Genérico|
|Cache de datos|NO|Redis Ltd.|Redis|Latest|tcp/ip|Proporciona caché en memoria de muy baja latencia para datos “calientes” (parámetros, mensajes, listados frecuentes). Es bueno porque evita consultas repetidas a la base de datos y acelera la respuesta percibida por el usuario. Para VapoManager reduce carga en Postgres y mejora la experiencia con recursos mínimos.|Genérico|
|Data Base (motor)|NO|PostgreSQL Global Dev. Group|PostgreSQL|18.x|tcp/ip|Proporciona almacenamiento relacional ACID con funciones avanzadas (JSONB, CTEs, extensiones) para reglas de negocio y transacciones. Es bueno porque es robusto, open source y muy estable, ideal para asegurar consistencia de remisiones y auditoría. Para nuestro caso puede correr en una instancia pequeña o migrar a RDS sin cambiar código.|Genérico|
|Monitoring platform|NO|Grafana Labs|Grafana|Latest|https|Proporciona tableros de métricas, búsqueda de logs y trazas end-to-end con estándares abiertos. Es bueno porque encontramos cuellos de botella y errores rápido, sin pagar un APM comercial. Para VapoManager ofrece observabilidad suficiente con costos casi nulos y una operación sencilla.|Genérico|
|CI/CD Pipeline|NO|GitHub|GitHub Actions|Latest|https|Proporciona automatización de build, pruebas, cobertura, análisis estático y despliegues. Es bueno porque evita errores manuales y mantiene la calidad con gates (≥80% cobertura, SAST/SCA). Para nuestro tamaño los minutos gratuitos alcanzan y el flujo de PRs es muy ágil.|Genérico|
|Parameter Catalog (servicio app)|NO|—|VapoManager Parameter Catalog (microservicio)|1.0|https|Proporciona un punto central para parámetros operativos/funcionales expuestos por API, con Redis como caché y Postgres como respaldo. Es bueno porque permite cambiar comportamientos sin redeploy, con versionado básico y auditoría. Para VapoManager da control y flexibilidad con código simple y costo bajo.||
|Message Catalog (servicio app)|NO|—|VapoManager Message Catalog (microservicio)|1.0|https|Proporciona plantillas de mensajes (asunto, cuerpo, variables) para email/SMS consumidas por la app. Es bueno porque mantiene comunicaciones consistentes y editables sin recompilar el backend. Para nuestro negocio agiliza cambios de texto y reduce errores en notificaciones.||
|Email Notification Gateway (SMS)|NO|Twilio|Api Notification|Latest|https|Proporciona envío de correos transaccionales con métricas y alta entregabilidad vía API. Es bueno porque evita operar un servidor SMTP y ofrece un free tier suficiente para nuestro volumen. Para VapoManager es plug-and-play y confiable.|Genérico|
|Key Vault|NO|HashiCorp|Azure Key Vault|Latest|https|Proporciona gestión segura de secretos (tokens, claves, cadenas de conexión) con políticas de acceso y rotación. Es bueno porque evita guardar credenciales en código o CI y aplica “least privilege” por servicio. Para VapoManager reduce riesgos de seguridad con una solución OSS que podemos empezar simple y escalar.|Genérico|

#### Hoja: BloquesConstrucciónDesarrollado

(No se encontró imagen asociada)

|Componente|¿Componente de Pago?|Tipo|Fabricante|Producto|Versión|Descripción|Justificación|
|---|---|---|---|---|---|---|---|
|Front End VapoManager|NO|Editor/IDE|Microsoft|Visual Studio Code|Latest|Editor liviano con soporte a TypeScript, debugging y extensiones (ESLint, Prettier, Tailwind, Git).|Elegimos VS Code porque necesitamos un entorno rápido y gratuito que no nos haga perder tiempo en configuraciones. Ofrece marketplace enorme con extensiones para Git, ESLint, Prettier y Tailwind que cubren todo el ciclo diario sin licencias. Su enfoque es productividad del desarrollador y su eficiencia está en arrancar liviano, con depuración integrada.|
|Front End VapoManager|NO|Biblioteca de desarrollo|Meta|React|19|Librería UI basada en componentes, con gran ecosistema.|React nos permite construir pantallas modulares con poco código y mucha reutilización. Ofrece un ecosistema maduro (hooks, context, devtools) y documentación abundante, por lo que el equipo puede avanzar sin curva de aprendizaje grande. Su enfoque es la composición por componentes y su eficiencia está en reusar piezas y mantener un rendimiento sólido en frontends pequeños.|
|Front End VapoManager|NO|Herramienta de build|Vite|Vite|5.x|Dev server muy rápido y bundling optimizado para producción.|Vite reduce el tiempo entre escribir código y ver resultados, y genera builds muy livianos para CDN. Ofrece dev-server instantáneo, HMR estable y empaquetado optimizado para publicar en S3 + CloudFront. Nos sirve porque acorta ciclos de desarrollo y despliegue, clave con recursos limitados.|
|Front End VapoManager|NO|Formularios y validación|RHF / ValTown|React Hook Form + Zod|7.x / 3.x|Formularios performantes con validación por esquema.|Los formularios son el corazón de la app; necesitamos que validen bien y se sientan rápidos.ofrece manejo de estado performante y Zod valida por esquemas reutilizables, evitando datos inválidos antes de llegar al backend. Nos sirve porque reduce errores y llamadas innecesarias. Su enfoque es UX y calidad de datos, y su eficiencia está en menos re-renders y menos retrabajos.|
|Front End VapoManager|NO|Pruebas|Vitest / RTL|Vitest + @testing-library/react|1.x / 16.x|Unit tests y pruebas de componentes basadas en accesibilidad.|Queremos cobertura sin inflar el proyecto. Vitest ejecuta rápido y prueba componentes desde la visión del usuario. Nos sirve para asegurar lo crítico (formularios, navegación). Su enfoque es feedback veloz y su eficiencia está en pruebas que corren en segundos y mantienen la calidad.|
|Back End VapoManager|NO|Editor/IDE|Eclipse Foundation|Eclipse IDE for Java|Latest|IDE para Java con soporte a Maven/Gradle, Git y plugins (Spring Tools, SonarLint, Docker).|Necesitamos un IDE gratuito y estable para Java. Eclipse ofrece plugins como Spring Tools, Git y soporte Docker/Containers que cubren el día a día sin licencias. Nos sirve porque reduce costos y mantiene todo en un único entorno. Su enfoque es costo-cero con funcionalidad completa y su eficiencia está en integrar build, debug y control de versiones en el mismo lugar.|
|Back End VapoManager|NO|Lenguaje de Desarrollo|OpenJDK|Java|21|Lenguaje LTS con mejoras de rendimiento y gestión de memoria moderna.|Elegimos la versión LTS por estabilidad y soporte prolongado. Ofrece mejoras de rendimiento y memoria y un ecosistema amplio sin costo de licencias. Nos sirve para operar de forma confiable y económica. Su enfoque es confiabilidad y su eficiencia está en rendimiento sólido con actualizaciones predecibles.|
|Back End VapoManager|NO|Framework de desarrollo|Spring|Spring Boot|3.5|Arranque rápido, autoconfiguración, perfiles y actuator.|Buscamos ir a producción rápido sin “plomería”. Spring Boot ofrece autoconfiguración, starters y Actuator con health checks listos. Nos sirve porque simplifica despliegue en contenedor y configura el proyecto con buenas prácticas por defecto. Su enfoque es productividad y su eficiencia está en menos configuración manual y más enfoque en negocio.|
|Back End VapoManager|NO|Asistente de Desarrollo / Inteligencia Artificial|GitHub / Microsoft|GitHub Copilot|0.11.0||GitHub Copilot 0.11.0 se seleccionó para VapoManager para acelerar el desarrollo y reducir errores repetitivos en el backend. Su capacidad de autocompletado inteligente permite a los desarrolladores generar código consistente y optimizado, mejorar la productividad y mantener un estándar de calidad incluso con un equipo pequeño o con menos experiencia. Además, facilita la implementación de nuevas funcionalidades y la integración de microservicios en el marketplace.|
|Back End VapoManager|NO|Herramienta de Calidad de Código / Análisis Estático|SonarSource|SonarQube|4.37||SonarQube 4.37 se eligió para Vapomanager para asegurar que el backend cumpla con estándares de calidad y seguridad desde las primeras etapas de desarrollo. Su análisis automático ayuda a detectar errores y vulnerabilidades antes de producción, facilitando la refactorización y el mantenimiento del código. Esto es esencial para un marketplace agrícola, donde la confiabilidad y la estabilidad de los microservicios que manejan transacciones y datos sensibles son críticas.|

#### Hoja: Valores

(No se encontró imagen asociada)

|Valores|Tipo Driver|Respuesta|Ponderación|Tipo bloque construcción|
|---|---|---|---|---|
|Desarrollo propio|Atributo de Calidad|SI|1|Core|
|Componente adoptado|Funcionalidad Crítica|NO|2|Soporte|
||||3|Genérico|
||||4|
||||5|
||||6|
||||7|

## Diagrama de Paquetes

#### Hoja: Diagrama Paquetes

#### Figura: Diagrama general de paquetes
![Diagrama general de paquetes](documentos/imagenes/DiagramadePaquetesVapoManager.png "Figura: Diagrama general de paquetes")

(Hoja vacía)

#### Hoja: Paquetes

(No se encontró imagen asociada)

|Diagrama|Paquetes|||
|---|---|---|---|
|Componente:|Arquetipo general|||
|Descripción:|Diagrama que muestra la distribución de paquetes orientada a una estrategia por capas de una arquitectura limpia (clean architecture) y la forma que estos paquetes pueden usar las estructuras de los demás.|||
|Paquete|Paquete padre|Descripción|Usa/Importa|
|co||Paquete raíz que indica o representa que la solución se desarrolla para el país Colombia.||
|edu|co|Paquete que indica que la solución se desarrolla para una compañía del sector educativo.||
|uco|edu|Paquete que indica que la solución se desarrolla para una compañía correspondiente a la Universidad Católica de Oriente (UCO).||
|ucochallenge|uco|Paquete que indica que todos los paquetes que se encuentran dentro de él conforman la solución de una aplicación denominada ucochallenge.||
|domain|ucochallenge|Paquete que contiene las entidades de negocio, modelos y reglas fundamentales del sistema. Aquí se definen los conceptos principales del dominio de la aplicación sin depender de ninguna tecnología externa.|crosscutting|
|application|ucochallenge|Paquete que define la lógica de aplicación y los casos de uso que coordinan la interacción entre el dominio y la infraestructura. Gestiona el flujo de datos, invoca servicios del dominio y orquesta la ejecución de tareas.|crosscutting|
|infrastructure|ucochallenge|Paquete que contiene los componentes técnicos y externos que permiten la implementación práctica del sistema: acceso a archivos, modelos PyTorch, persistencia, red, GUI, etc. Su objetivo es dar soporte técnico a la capa de aplicación.|crosscutting|
|crosscutting|ucochallenge|Paquete que agrupa todos los elementos de la capa de crosscuting o transversal de una arquitectura limpia para la aplicación ucochallenge.||
|<<entity>>|domain|Representa la entidad de negocio principal del dominio encargada de modelar la entidad del sistema. Define sus atributos, comportamientos, validaciones y contratos asociados.|application|
|rules|entity|Agrupa las reglas de negocio y validaciones que aplican a la entidad, garantizando la integridad y coherencia del dominio. Aquí se establecen restricciones (como por ejemplo: unicidad de email, documento o número móvil).||
|impl|rules|Contiene las implementaciones concretas de las reglas de negocio definidas en el paquete rules. Cada clase implementa una validación específica (como por ejemplo: UniqueEmail, UniqueIDNumberIDType, UniqueMobileNumberFormat).|<<entity>>, model, port.out|
|format|impl|Contiene las reglas específicas de formato y estructura de datos (como por ejemplo: validación de formato de email o número de teléfono).||
|model|<<entity>>|Contiene las clases de entidad y objetos de valor que describen los datos esenciales del usuario (como por ejemplo: User, UserFilter, UserSearchQuery). Define la estructura y los atributos de la entidad de forma independiente de la infraestructura.|<<transaction>>|
|port.out|<<entity>>|Define las interfaces o contratos que permiten la interacción del dominio con componentes externos (por ejemplo: repositorios, fuentes de datos o APIs). No contiene lógica de persistencia, solo la definición de cómo el dominio espera comunicarse.|<<transaction>>, model|
|<<transaction>>|domain|Define los objetos y reglas de negocio relacionados con las transacciones dentro del dominio. Una transacción representa una operación lógica completa, como un proceso de pago, registro, actualización de datos o incluso una operación de paginación o búsqueda que requiere mantener consistencia e integridad en el flujo de datos. Este paquete abstrae los elementos que garantizan que las operaciones se ejecuten de manera coherente y controlada dentro del modelo de dominio.|<<entity>>|
|<<entity>>|application|Contiene las entidades de aplicación que representan objetos de negocio usados por los casos de uso. Actúan como un puente entre el dominio y la lógica de aplicación, adaptando los modelos del dominio a las necesidades específicas del flujo de la aplicación.||
|<<transaction>>|<<entity>>|Define las transacciones de aplicación, es decir, operaciones completas que involucran varias entidades o acciones dentro de un mismo flujo (por ejemplo, operaciones de paginación, búsqueda o validaciones). Gestiona la coordinación entre entidades y la consistencia de los procesos.||
|interactor|<<transaction>>|Contiene los interactores o controladores de aplicación que ejecutan los casos de uso definidos. Su función es orquestar el flujo de la transacción, coordinando las entidades, mapeadores y servicios externos.||
|impl|interactor|Contiene las implementaciones concretas de los interactores definidos en la capa de aplicación. Cada clase aquí representa una acción funcional del sistema (por ejemplo: crear, buscar, actualizar, eliminar).|mapper, interactor, dto, usecase|
|dto|<<transaction>>|Contiene los Data Transfer Objects (DTOs) que definen la estructura de los datos intercambiados entre las capas. Facilita la comunicación limpia y desacoplada entre dominio, aplicación e infraestructura.|<<transaction>>|
|mapper|<<transaction>>|Se encarga de la conversión y mapeo de objetos entre las entidades del dominio, los DTOs y otros modelos de la aplicación. Garantiza consistencia de datos al trasladar información entre capas.||
|usecase|<<transaction>>|Define los casos de uso específicos del sistema. Cada clase representa una operación que cumple un objetivo de negocio concreto, usando los interactores, mappers y reglas necesarias.||
|impl|usecase|Contiene las implementaciones concretas de los casos de uso, especificando cómo se ejecutan las acciones definidas en las interfaces del paquete usecase.|<<transaction>>, port.out, usecase|
|rules|<<transaction>>|Define las reglas de negocio a nivel de aplicación, que se encargan de validar o restringir la ejecución de ciertos flujos. Estas reglas complementan las del dominio pero aplicadas a la lógica de aplicación.||
|catalog|application|Contiene los servicios o módulos encargados de gestionar catálogos o listas de referencia dentro de la aplicación. Estos catálogos pueden representar datos estáticos o configuraciones utilizadas por otros casos de uso, como listas de tipos, estados o categorías.||
|hateoas|application|Implementa los componentes relacionados con HATEOAS (Hypermedia As The Engine Of Application State), facilitando la construcción de respuestas enriquecidas para APIs RESTful. Añade enlaces dinámicos que describen posibles acciones sobre los recursos.||
|interactor|application|Define los interactores o coordinadores de lógica de aplicación, que ejecutan las operaciones necesarias para cumplir un caso de uso. Actúan como punto de conexión entre la interfaz de usuario o API y la lógica del dominio.|mapper, application, usecase, dto|
|impl|interactor|Contiene las implementaciones concretas de los interactores definidos en el paquete interactor. Cada clase en este paquete materializa la lógica de orquestación de casos de uso específicos, coordinando la comunicación entre las entidades del dominio, los servicios transaccionales y los mapeadores. En esta capa se ejecutan las acciones prácticas de la aplicación, como procesar solicitudes, validar datos y delegar tareas a otras capas.|application, usecase, interactor|
|notification|application|Gestiona las notificaciones generadas por la aplicación (por ejemplo, eventos, alertas o mensajes al usuario). Puede integrarse con sistemas externos o internos para el envío de correos, mensajes o registros de auditoría.||
|<<transaction>>|application|Define las operaciones transaccionales que agrupan una o varias acciones del sistema bajo un mismo contexto. Garantiza la consistencia y el manejo adecuado de las operaciones, como paginación, registros o actualizaciones complejas.||
|dto|<<transaction>>|Contiene los Data Transfer Objects (DTOs) específicos de las transacciones. Permiten estructurar y transportar datos entre capas de la aplicación de manera controlada y desacoplada.||
|usecase|application|Define los casos de uso de la aplicación, cada uno representando una funcionalidad concreta del sistema. Se encargan de coordinar las entidades, reglas y servicios necesarios para cumplir un objetivo de negocio.||
|primary|infrastructure|Contiene los adaptadores primarios, es decir, los puntos de entrada al sistema. Aquí se incluyen controladores, interfaces REST, listeners o cualquier componente que reciba solicitudes externas y las dirija hacia la capa de aplicación.||
|secondary|infrastructure|Contiene los adaptadores secundarios, responsables de la comunicación con servicios externos o recursos del sistema (bases de datos, APIs, colas, almacenamiento, etc.). Implementan las interfaces definidas por los puertos de salida del dominio.||
|config|primary|Define la configuración técnica y de entorno del sistema, incluyendo beans, inyección de dependencias, configuración de servicios, seguridad, rutas, propiedades, etc.||
|loggin|primary|Contiene las clases y configuraciones de logging, responsables de capturar, registrar y formatear los eventos o errores de la aplicación para su monitoreo o auditoría.||
|controller|primary|Contiene los controladores principales de la aplicación (por ejemplo, controladores REST o endpoints). Se encargan de recibir peticiones, delegarlas a los casos de uso y devolver respuestas al cliente.|dto, interactor.impl, client, response|
|handler|controller|Define los manejadores o coordinadores encargados de procesar las solicitudes recibidas por los controladores. Se enfocan en la validación, transformación y envío de datos a las capas adecuadas.||
|response|controller|Contiene los modelos de respuesta que estructuran la salida enviada al cliente. Define objetos formateados (por ejemplo, JSON) para asegurar consistencia y claridad en las respuestas.||
|adapters|secondary|Contiene los adaptadores concretos que conectan el sistema con componentes externos (bases de datos, APIs, brokers, etc.). Cada adaptador implementa un contrato definido en los puertos de salida del dominio.||
|service|adapters|Contiene los servicios externos o auxiliares utilizados por los adaptadores, tales como integraciones con APIs de terceros, mensajería o tareas de infraestructura.|orchestration|
|client|service|Contiene los clientes específicos de comunicación externa, por ejemplo, clientes HTTP, gRPC o mensajería. Gestiona la conexión y el intercambio de datos con servicios remotos.|repository, catalog, dto|
|dto|service|Define los objetos de transferencia de datos usados en la comunicación con servicios externos. Facilita la serialización y deserialización de datos hacia y desde clientes o APIs.||
|repository|adapters|Implementa los repositorios de datos que gestionan la persistencia. Se encarga del acceso a bases de datos, almacenamiento o fuentes de datos externas.|entity|
|entity|repository|Contiene las entidades de persistencia, es decir, las representaciones de datos tal como se almacenan en la base de datos (por ejemplo, entidades JPA o modelos ORM).||
|mapper|repository|Contiene los mapeadores que transforman datos entre las entidades de persistencia (entity) y las entidades del dominio o aplicación.|catalog, entity|
|ports|adapters|Define los puertos de comunicación (interfaces) que establecen los contratos entre los adaptadores y la lógica de negocio. Permite el desacoplamiento entre infraestructura y dominio.||
|service|ports|Contiene las implementaciones concretas de los servicios definidos en los puertos. Actúan como puente entre la infraestructura y la lógica de negocio.||
|adapter|secondary|Reúne los componentes concretos que implementan la comunicación hacia fuentes externas, consolidando la funcionalidad de bajo nivel de infraestructura.||
|<<object>>|crosscutting|Contiene las clases o estructuras genéricas reutilizables que se utilizan en distintas capas de la aplicación. Estos objetos suelen representar modelos de utilidad, constantes o componentes que no pertenecen exclusivamente al dominio, pero son necesarios en varias partes del sistema.||
|secretos|crosscutting|Agrupa las constantes, enumeraciones o llaves de configuración que se emplean a lo largo de todo el sistema. Aquí se definen valores fijos como nombres de propiedades, claves de seguridad, identificadores o etiquetas de configuración.||
|helper|crosscutting|Contiene las clases de apoyo o utilidades comunes que simplifican operaciones frecuentes, como formateo de datos, validaciones, manejo de fechas, conversiones o cálculos. Su objetivo es evitar duplicación de lógica en otras capas.||
|config|crosscutting|Contiene la configuración transversal y global del sistema, como parámetros de entorno, seguridad, propiedades compartidas o inicialización de dependencias. Su propósito es centralizar la configuración que afecta a múltiples capas.||

#### Hoja: Diagrama Paquetes Frontend

#### Figura: Diagrama de paquetes frontend
![Diagrama de paquetes frontend](documentos/imagenes/DiagramaPaquetesFrontendVapoManager.png "Figura: Diagrama de paquetes para frontend")

(Hoja vacía)

#### Hoja: Paquetes Frontend

(No se encontró imagen asociada)

|Diagrama|Paquetes|||
|---|---|---|---|
|Componente:|Arquetipo general|||
|Descripción:|Diagrama que muestra la distribución de paquetes orientada a una estrategia por capas de una arquitectura limpia (clean architecture) y la forma que estos paquetes pueden usar las estructuras de los demás.|||
|Paquete|Paquete padre|Descripción|Usa/Importa|
|VapoManager-front||Paquete raíz que agrupa toda la aplicación frontend basada en React. Contiene la estructura general, configuración de compilación, dependencias y entorno.|src, public, node_modules, dist|
|dist|webmanager-front|Carpeta de salida del proyecto compilado. Contiene los archivos generados después del proceso de build (listos para producción).|assets|
|assets|dist|Archivos estáticos procesados (imágenes, íconos, fuentes o bundles finales) listos para ser servidos en producción.||
|node_modules|webmanager-front|Contiene todas las dependencias externas instaladas mediante NPM necesarias para la ejecución y compilación del proyecto React.|resources|
|resources|node_modules|Reúne recursos externos o bibliotecas complementarias importadas desde dependencias NPM, que se utilizan para extender la funcionalidad del sistema (por ejemplo, temas, íconos o componentes de terceros).||
|public|webmanager-front|Incluye los recursos públicos y estáticos que se sirven directamente al navegador, como el archivo index.html, íconos, imágenes o manifiestos.||
|src|webmanager-front|Carpeta principal del código fuente de la aplicación. Contiene todos los módulos de desarrollo, incluyendo componentes, vistas, APIs, rutas, servicios, esquemas y utilidades.|api, auth, assets, components, config, pages, pathTo, routes, schemas, service, utils|
|api|src|Define los servicios de comunicación con el backend, incluyendo funciones o clases para realizar peticiones HTTP o GraphQL. Centraliza las llamadas a APIs externas y gestiona las respuestas.|utils, config, schemas|
|assets|src|Contiene los recursos estáticos internos del proyecto, como imágenes, íconos, fuentes o archivos multimedia utilizados por los componentes de la aplicación.||
|auth|src|Módulo de autenticación con Auth0. Incluye configuración de proveedores, hooks, contextos y componentes de login/logout. Gestiona el acceso y protección de rutas seguras.|utils, api|
|components|src|Agrupa los componentes reutilizables de la interfaz de usuario (botones, formularios, modales, layouts). Facilita la modularidad visual del sistema.|ui, utils|
|ui|components|Submódulo con elementos visuales básicos reutilizables en la interfaz (botones, inputs, contenedores).||
|config|src|Define configuraciones globales, como variables de entorno, endpoints y parámetros del entorno.|utils|
|pages|src|Contiene las vistas o páginas principales de la aplicación. Cada vista representa una ruta o pantalla específica (login, dashboard, perfil, etc.).|users, utils, components, pathTo|
|users|pages|Módulo específico de gestión de usuarios. Contiene vistas, componentes y lógica para perfiles, roles y permisos.|api, schemas, components|
|pathTo|src|Módulo que gestiona rutas internas y alias de navegación entre vistas.|routes, utils|
|routes|src|Define las rutas principales de la aplicación (por ejemplo, React Router). Gestiona la navegación entre las páginas del sistema.|pages, auth|
|schemas|src|Contiene los esquemas de validación de datos (por ejemplo con Zod o Yup), asegurando coherencia entre frontend y backend.|utils|

## Diagrama de Componentes:

#### Hoja: Diagrama Componentes Backend

#### Figura: Diagrama de componentes backend
![Diagrama de componentes backend](documentos/imagenes/DiagramaComponentesBackend.png "Figura: Componentes principales del backend")

(Hoja vacía)

#### Hoja: Componentes Backend

(No se encontró imagen asociada)

|Componente|Descripción|Motivación|Depende/Usa|Tipo Componente|
|---|---|---|---|---|
|Microservice|Contenedor lógico que agrupa los microservicios de dominio y define los límites funcionales del backend de VapoManager.|Permite separar responsabilidades por contexto y habilita la evolución independiente de cada servicio crítico.|Spring Boot 3.5.7, Java 21|Arquitectura de dominio|
|CrossCutting|Capa transversal con librerías comunes de observabilidad, seguridad, validaciones y utilidades compartidas.|Reduce duplicidad de código y asegura comportamientos homogéneos en todos los servicios.|Microservice, Auth0 v4.10.0, Azure Key Vault v1.13|Capa transversal|
|Spring Framework 3.1.5|Framework base que provee inyección de dependencias, gestión de eventos y soporte modular.|Entrega un ecosistema maduro para construir servicios robustos alineados con Java 21.|Java 21|Framework|
|Java 21|Lenguaje de programación LTS usado para implementar los microservicios y jobs del backend.|Brinda estabilidad, mejoras de rendimiento y soporte extendido compatible con el stack de Spring.|N/A|Lenguaje|
|Spring Boot 3.5.7|Plataforma de arranque que autoconfigura el runtime, expone Actuator y empaqueta la aplicación lista para contenedores.|Acelera el desarrollo, reduce configuración manual y facilita la observabilidad integrada.|Spring Framework 3.1.5, Java 21|Framework de ejecución|
|Spring Cloud Gateway 2024.x|Gateway reactivo que enruta solicitudes, aplica filtros, autentica y gobierna el tráfico hacia los microservicios.|Centraliza seguridad, resiliencia y políticas de acceso para todas las APIs backend.|Spring Boot 3.5.7, Auth0 v4.10.0|API Gateway|
|VapoManager 0.0.1-Snapshot|Artefacto principal del backend que expone APIs de pedidos, inventario, catálogos y reportes.|Implementa la lógica de negocio central y coordina integraciones con almacenamiento y servicios externos.|Spring Boot 3.5.7, Spring Cloud Gateway 2024.x, PostgreSQL 18.x, Redis Cloud v7.4|Microservicio principal|
|Redis Cloud v7.4|Servicio de caché administrada en memoria usado para reservas, parámetros y sesiones temporales.|Disminuye la carga sobre la base de datos y garantiza respuestas rápidas con expiración controlada.|VapoManager 0.0.1-Snapshot|Almacenamiento en memoria|
|PostgreSQL 18.x|Base de datos relacional que almacena transacciones, inventarios, bitácoras y configuraciones persistentes.|Garantiza integridad ACID, consultas complejas y extensiones necesarias para el dominio.|VapoManager 0.0.1-Snapshot, CrossCutting|Base de datos|
|Prometheus v2.54.0|Motor de monitoreo que recolecta métricas de infraestructura y de los Actuator del backend.|Provee telemetría detallada para reaccionar ante degradaciones y cumplir los acuerdos de servicio.|Spring Boot 3.5.7, Render|Monitoreo|
|Grafana Cloud v11.x|Plataforma de visualización que construye tableros y alertas sobre métricas y logs del backend.|Entrega observabilidad centralizada y alertas accionables para operaciones y negocio.|Prometheus v2.54.0|Observabilidad|
|Auth0 v4.10.0|Proveedor de identidad que maneja autenticación, autorización y federación de usuarios.|Asegura accesos con políticas 2FA, delega gestión de credenciales y simplifica cumplimiento normativo.|Spring Cloud Gateway 2024.x, CrossCutting|Gestión de identidad|
|Azure Key Vault v1.13|Bóveda de secretos para llaves, certificados y credenciales de servicios backend.|Protege información sensible y permite rotación segura sin redeploy del código.|CrossCutting, VapoManager 0.0.1-Snapshot|Gestión de secretos|
|Notification API|Servicio especializado para emitir notificaciones transaccionales (correo/SMS) a clientes y operadores.|Mantiene informados a los actores críticos y automatiza flujos de comunicación del negocio.|VapoManager 0.0.1-Snapshot, Auth0 v4.10.0|Integración externa|
|AWS S3|Almacenamiento de objetos para adjuntos, reportes y evidencias operativas del backend.|Permite escalar archivos estáticos con durabilidad alta y entrega global a bajo costo.|VapoManager 0.0.1-Snapshot, CrossCutting|Almacenamiento de objetos|
|Render|Plataforma PaaS que orquesta despliegues, escalado y health checks de los microservicios.|Reduce complejidad operativa y habilita entregas continuas sin administrar servidores.|Spring Boot 3.5.7, GitHub Actions v4.0.0|Plataforma de despliegue|
|GitHub Actions v4.0.0|Pipeline CI/CD que compila, prueba, analiza y despliega los servicios backend.|Automatiza la entrega continua y garantiza trazabilidad desde el repositorio hasta Render.|Repositorio Git, Render|CI/CD|

#### Hoja: Diagrama Componentes frontend

#### Figura: Diagrama de componentes frontend
![Diagrama de componentes frontend](documentos/imagenes/DiagramaComponentesFrontend.png "Figura: Componentes principales del frontend")

(Hoja vacía)

#### Hoja: Componentes Frontend

(No se encontró imagen asociada)

|Diagrama|Componentes||||
|---|---|---|---|---|
|Componente:|Arquetipo general||||
|Descripción:|Diagrama que muestra el 100% de los componentes que serán construidos o adoptados para proceder con la construcción del componente indicado. Adicionalmente, indica cómo estos componentes están relacionados.||||
|Componente|Descripción|Motivación|Depende/Usa|Tipo Componente|
|VapoManager 0.0.1-Snapshot|Componente principal del frontend de la aplicación. Implementa la interfaz de usuario (SPA) y gestiona la interacción con los servicios backend.|Sirve como punto de entrada visual del sistema, permitiendo la comunicación del usuario con las funcionalidades de negocio a través de una interfaz moderna y reactiva.|React 18.1.0, Vite 7.1.12, TypeScript 5.9.0|Componente propio (SPA)|
|React 18.1.0|Biblioteca JavaScript para construir interfaces de usuario basadas en componentes. Permite crear vistas dinámicas y reactivas mediante el manejo eficiente del DOM virtual.|Proporciona una base sólida para el desarrollo de interfaces modernas, escalables y mantenibles, simplificando la creación de componentes reutilizables.|Axios 1.11.2, React Router 6.10.4|Framework/Library UI|
|React Router 6.10.4|Biblioteca de enrutamiento para React que permite la navegación entre vistas dentro de una SPA.|Maneja la navegación y el control de rutas sin recargar la página, mejorando la experiencia del usuario.|React 18.1.0|Library (Routing)|
|Axios 1.11.2|Biblioteca para realizar peticiones HTTP desde el cliente hacia los servicios backend.|Facilita la comunicación con APIs REST, simplificando el consumo de servicios y el manejo de respuestas.|React 18.1.0|Library (Networking)|
|Vite 7.1.12|Herramienta de bundling y servidor de desarrollo ultrarrápido para aplicaciones frontend.|Optimiza el tiempo de desarrollo y compilación, ofreciendo recarga en caliente y un entorno más ágil para trabajar con React y TypeScript.|PostCSS 2.8.0, Tailwind 3.3.0, TypeScript 5.9.0|Framework de construcción (Bundler)|
|Tailwind 3.3.0|Framework CSS orientado a utilidades que permite crear interfaces consistentes y modernas de manera eficiente.|Simplifica el diseño mediante clases predefinidas, promoviendo la consistencia visual y la productividad del desarrollo frontend.|PostCSS 2.8.0, Vite 7.1.12|UI Library (Estilos)|
|PostCSS 2.8.0|Procesador CSS que transforma estilos con plugins (autoprefixer, nesting, etc.) y optimiza la generación de CSS para producción.|Permite mayor compatibilidad entre navegadores y automatiza tareas repetitivas del desarrollo de estilos.|Vite 7.1.12|CSS Processor|
|TypeScript 5.9.0|Lenguaje de programación que extiende JavaScript añadiendo tipado estático y características de orientación a objetos.|Mejora la mantenibilidad, la detección de errores en tiempo de desarrollo y la robustez del código frontend.|Vite 7.1.12, React 18.1.0|Lenguaje base|

## Diagrama de Secuencia:

#### Hoja: Diagrama Secuencia

(Hoja vacía)

#### Hoja: Documentación

(No se encontró imagen asociada)

|Diagrama|Secuencia|||
|---|---|---|---|
|Transacción:|Secuencia de una transacción general|||
|Descripción:|Modela una secuencia de una transacción general con el fin de poder mostrar cómo funciona la interacción entre las diferentes capas de la arquitectura definida.|||
|Líneas de Tiempo||||
|Nombre|Descripción|||
|Cliente|Encargado de iniciar la interacción con el sistema. Envía solicitudes a la API en formato JSON, esperando recibir una respuesta exitosa o de error. Representa al usuario o aplicación externa que consume los servicios.|||
|Api|Encargada de recibir las solicitudes enviadas por el cliente, procesarlas, mapear los datos JSON a objetos DTO y delegar la ejecución al componente Facade. Devuelve respuestas estandarizadas (OK o Error) al cliente.|||
|Facade|Actúa como intermediario entre la API y la lógica de negocio. Recibe el DTO, lo convierte en un objeto de dominio y delega la ejecución del proceso al caso de uso (UseCase). Orquesta la comunicación entre capas.|||
|UseCase|Encargado de ejecutar la lógica de negocio principal. Valida las reglas del dominio, coordina la ejecución de validaciones y llama a la capa de datos (Data) para realizar operaciones de actualización o consulta. Garantiza la consistencia transaccional.|||
|Data|Encargada de interactuar con las fuentes de información (bases de datos, repositorios o servicios externos). Ejecuta las operaciones de almacenamiento, actualización o recuperación de datos, devolviendo los resultados a la capa de negocio.|||
|Interacción||||
|Acción|Origen|Destino|Descripción|
|1. ejecutarActualizacion(json)|Cliente|Api|El cliente solicita a la API ejecutar una acción y envía los datos en formato JSON.|
|1.1 mapJsonToDTO(json)|Api|Api|La API mapea el JSON recibido a un objeto DTO válido (parseo y validaciones básicas de formato).|
|2. ejecutarActualizacion(dto)|Api|Facade|La API delega la ejecución a la fachada correspondiente, entregando la información en un objeto DTO.|
|2.1 execute(dto)|Facade|Interactor|La fachada invoca al interactor para iniciar el flujo del caso de uso con el DTO.|
|2.2 mapDTOToDomain(dto)|Interactor|Domain|El interactor transforma el DTO al modelo de dominio, preservando reglas y semántica.|
|3. ejecutarActualizacion(domain)|Facade|UseCase|La fachada (a través del interactor) inicia el caso de uso, entregándole el objeto de dominio.|
|4. validarReglasNegocio(domain)|UseCase|UseCase|El caso de uso verifica el cumplimiento de reglas/políticas de negocio para asegurar una transacción consistente (puede lanzar excepciones).|
|5. ejecutarValidaciones(data)|UseCase|Validator|El caso de uso envía los datos a los validadores específicos (loop opcional) para verificaciones de formato, consistencia y negocio.|
|5.1 mapDomainToEntity(data)|Validator|Entity|El validador transforma los datos de dominio al modelo de persistencia (Entidad) y retorna la Entity preparada.|
|5.2 ejecutarActualizacion(entity)|UseCase|Data|Se solicita la operación contra la fuente de información usando la Entity. Solo ocurre si todas las reglas se cumplieron.|
|5.3 execute(entity)|Entity|Repository|La entidad (o capa de datos) delega en el repositorio la escritura/actualización física.|
|5.4 return Data<Entity>|Repository|Entity|El repositorio devuelve el resultado de la operación (filas afectadas/Entity actualizada/metadata).|
|5.5 return VO|Entity|UseCase|La capa de datos/entidad retorna al caso de uso un VO/resultado de negocio listo para exponer.|
|6. mapVOtoDTO(vo)|Interactor|Interactor|El interactor mapea el resultado de negocio (VO) a un DTO de salida para la API.|
|7. return DTO|Interactor|Api|El interactor devuelve a la API el DTO listo para serializar.|
|8. return OK o Error|Api|Cliente|La API serializa el DTO a JSON y devuelve la respuesta al cliente. En caso de error, retorna el detalle correspondiente en formato JSON.|

#### Figura: Diagrama de secuencia
![Diagrama de secuencia](documentos/imagenes/DiagramaSecuencias.png "Figura: Diagrama de secuencia del proceso")
