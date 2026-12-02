# Autorización de Pagos: del prototipo a la aplicación

> Para TI y Dirección de Grupo Vallas. Compara el prototipo con el que arrancó el proyecto y la aplicación que lo sustituye. Detalle técnico: `documentacion-tecnica.md`. Uso diario: `manual-usuario.md`.

> Desarrollado por **Bambú Tech Services**, Eduardo Vargas (eduardo.vargas@bambu-techservices.com · vargas.eduardo@gpovallas.com). Versión 1.0, diciembre 2026. Repositorio: `https://github.com/EduVargasBambu/ns-to-slack`.

## 1. Resumen

El equipo de NetSuite de Grupo Vallas construyó un prototipo que probó la idea: avisar por Slack a cada directivo y llevarlo a una pantalla de NetSuite para aprobar facturas. Ese prototipo fue el punto de partida y confirmó que el flujo funciona.

Sobre esa base se construyó una **aplicación** completa. Mantiene la idea original y agrega lo que hace falta para usarla en producción:

- **Seguridad:** quien aprueba y en qué nivel lo decide NetSuite, no el enlace.
- **Control:** cada acción queda en una bitácora (quién, cuándo, desde dónde y por qué).
- **Ciclo semanal completo:** concentrado del lunes, aprobación en orden, descarte con motivo, aviso a Tesorería y vencimiento del sábado.
- **Una sola pieza instalable:** todos los objetos viven en un proyecto versionado que se instala igual en el sandbox y en producción.

**Términos que usa este documento**

| Término | Significado |
|---|---|
| CXP | Cuentas por Pagar |
| Junta | La reunión semanal en la que se revisan las facturas por pagar |
| Concentrado | La lista de facturas de una junta, que se genera cada lunes |
| Sandbox | La cuenta de pruebas de NetSuite, copia de producción |
| Suplente | Quien puede aprobar en lugar del aprobador de un nivel |
| DM | Mensaje directo de Slack a una persona |

## 2. Qué cambió

El objetivo del prototipo era probar la idea, así que es normal que dejara fuera temas de seguridad y operación. Las tablas muestran qué se agregó en cada tema.

### Seguridad

| Tema | Prototipo | Aplicación |
|---|---|---|
| Token de Slack | Escrito dentro del código | Guardado en **API Secrets** de NetSuite; el código nunca lo contiene |
| Quién aprueba y en qué nivel | Los definía el enlace (nivel, aprobador y búsqueda) | Salen de la sesión de NetSuite (o del enlace firmado de cada persona) y del estado de cada factura; el enlace no decide el nivel ni la búsqueda |
| Acceso sin usuario de NetSuite (CEOs) | La pantalla de aprobación era pública para cualquiera con el enlace | Enlace **personal, firmado y con caducidad de 7 días**; se revoca al instante por persona, por nivel o para todos |
| Datos que se muestran en pantalla | Se insertaban tal cual en la página | Se muestran como texto, lo que evita que un dato ejecute código en el navegador |
| Peticiones falsificadas | Sin protección | Cada acción exige una marca que solo envía la propia página |
| Mensajes que llegan desde Slack | Sin verificación | Lista la verificación de la firma de Slack para la siguiente etapa (botones dentro de Slack) |

### Negocio

| Tema | Prototipo | Aplicación |
|---|---|---|
| Registro de acciones | Solo el log técnico del script | **Bitácora** propia: quién, cuándo, nivel, canal y motivo. Lista para Contraloría |
| Descartar una factura | No existía | Descarte con motivo (obligatorio si se configura) y aviso a CXP |
| Concentrado de la junta | No existía; cada nivel veía lo que arrojaba su búsqueda | Un **concentrado por junta**, generado cada lunes, con totales y archivo CSV |
| Orden de aprobación | Cuatro búsquedas encadenadas, una por nivel | Una sola búsqueda; la aplicación lleva el nivel de cada factura |
| Aviso a Tesorería | No existía | Aviso al autorizarse y vista de "autorizadas por pagar" |
| Facturas sin terminar | Se quedaban esperando indefinidamente | El sábado vencen y vuelven a quedar disponibles para la siguiente junta |
| Monedas | Total sumado y mostrado siempre como MXN | Totales separados por moneda (MXN, USD y otras) |
| Aprobaciones previas | Sin reglas | Reglas definidas: la del Director se conserva; las demás se rehacen si la factura vuelve |
| Prioridad y datos del proveedor | No existían | Prioridad (Alto, Medio, Bajo), descripción del proveedor y orden por subsidiaria |

### Operación

| Tema | Prototipo | Aplicación |
|---|---|---|
| Destinatarios | Un despliegue del script por aprobador, con su ID de Slack como parámetro | Un solo proceso avisa a todos los aprobadores según los niveles configurados |
| Cambiar aprobadores o canales | Editar parámetros de scripts | Registros de configuración en NetSuite; no se toca código |
| Lotes grandes | Sin control de unidades de NetSuite; un lote grande podía quedar a medias | Procesa por partes, no deja facturas a medias al detenerse y reanuda solo |
| Direcciones del sandbox | La URL de la pantalla estaba escrita en el código | Se calcula en cada cuenta; el mismo código sirve en sandbox y producción |
| Campos de aprobación | Existían solo en el sandbox | Viajan con la aplicación |
| Uso en el celular | Tabla de escritorio | Pantalla adaptada a celular (tarjetas) y a escritorio |

## 3. Por qué una aplicación y no scripts sueltos

El prototipo eran dos scripts y varios campos creados a mano en el sandbox. La aplicación es un **proyecto SDF** (SuiteCloud Development Framework): un paquete que contiene todo lo que necesita y se instala de una vez.

| Ventaja | Qué significa para Grupo Vallas |
|---|---|
| **Todo en un solo paquete** | Listas, registros, campos, scripts, sus despliegues y el menú viajan juntos. Solo se capturan a mano las claves (API Secrets), la configuración, los niveles y la búsqueda de facturas. |
| **Misma instalación en sandbox y producción** | El código y los objetos que se probaron en el sandbox son los mismos que llegan a producción. Se instala desde VS Code: validar y desplegar. |
| **Historial de cambios** | Todo vive en un repositorio git: se sabe qué cambió, cuándo y por qué, y se puede volver a una versión anterior. |
| **Revisión antes de instalar** | NetSuite valida el paquete antes de aplicarlo; los errores aparecen antes de llegar a la cuenta. |
| **Sin choques con lo existente** | Todos los objetos llevan el prefijo `gpv` y no pisan campos ni scripts que ya existan en la cuenta. |
| **Configurable sin programar** | Aprobadores, suplentes, canales y motivo obligatorio se cambian en registros de NetSuite. |
| **Su propio menú** | La aplicación aparece en NetSuite con su menú: Centro de Autorización, Concentrado, Bitácora, Niveles y Configuración. |

Se eligió un proyecto de **personalización de cuenta** (no una SuiteApp de distribución) porque la aplicación es para un solo cliente: es más simple de instalar y mantener.

## 4. Arquitectura

### Antes

```mermaid
flowchart LR
    MR["Script de avisos<br/>(uno por aprobador)"] -->|"DM con enlace<br/>nivel y búsqueda en la URL"| Slack
    Slack --> SL["Pantalla pública<br/>de aprobación"]
    SL -->|"marca la casilla<br/>del nivel del enlace"| Factura
```

### Ahora

```mermaid
flowchart LR
    Lunes["Concentrado<br/>del lunes"] --> Linea["Línea por factura<br/>(estado y nivel)"]
    Lunes -->|"resumen y DMs"| Slack
    Slack -->|"enlace (sesión de NS<br/>o enlace firmado)"| Centro["Centro de<br/>Autorización"]
    Centro --> Servicio["Servicio de<br/>aprobación"]
    Servicio --> Factura
    Servicio --> Bitacora["Bitácora"]
    Servicio --> Linea
    Servicio -->|"avisos"| Slack
    Sabado["Vencimiento<br/>del sábado"] --> Linea
```

- **Una sola lógica de negocio:** aprobar y descartar pasan siempre por el mismo servicio, venga la persona por NetSuite o por enlace. Las reglas no se repiten en varios lugares.
- **El estado vive en NetSuite:** cada factura tiene una línea con su estado y su nivel. La pantalla solo muestra y pide; no decide.
- **Slack avisa, NetSuite decide:** Slack lleva a la persona al Centro; la aprobación ocurre en NetSuite, también la de quien entra por enlace sin usuario.

### La semana

```mermaid
flowchart LR
    A["Lunes<br/>se genera el concentrado"] --> B["Director → CFO →<br/>CO-CEO 1 → CO-CEO 2"]
    B -->|"aprobada por todos"| C["Autorizada<br/>aviso a Tesorería"]
    B -->|"descartada"| D["Disponible para<br/>la siguiente junta"]
    B -->|"sábado sin terminar"| D
```

## 5. Checklist de calidad

| Práctica | Estado | Evidencia |
|---|---|---|
| Convenciones de nombres e identificadores | ✅ | `CONVENTIONS.md`: código en inglés, textos en español, prefijo `gpv` y glosario de términos |
| Arquitectura por capas | ✅ | Reglas de negocio separadas de lo que lee y escribe en NetSuite y de Slack |
| Pruebas automáticas | ✅ | 205 pruebas en 16 archivos; cubren estados, reglas de aprobación, seguridad del enlace y avisos |
| Revisión automática de estilo y errores | ✅ | ESLint y Prettier |
| Revisión de tipos | ✅ | JSDoc revisado con TypeScript |
| Proyecto versionado e instalable | ✅ | Proyecto SDF en git; misma instalación en sandbox y producción |
| Secretos fuera del código | ✅ | Token de Slack y claves en API Secrets |
| Bitácora de cada acción | ✅ | Registro propio, incluidos los intentos no autorizados |
| Documentación | ✅ | Documentación técnica con guía de instalación, manual de usuario y este comparativo; los tres se revisaron con un lector sin contexto previo |
| Probado en el sandbox | ✅ | Ciclo completo: concentrado, aprobación, descarte, enlace externo, Tesorería y vencimiento |
| Pruebas de los procesos programados | ⏳ | Los procesos del lunes y del sábado no tienen pruebas automáticas completas (sí sus reglas); se probaron a mano en el sandbox |

## 6. Pendientes antes de producción

- **Revocar el token de Slack del prototipo:** sigue escrito en su código. Hay que revocarlo y generar uno nuevo.
- **Rol mínimo:** hoy el Centro de Autorización (por NetSuite y por enlace) y el gateway de Slack se ejecutan como Administrador. Hay que crear un rol con solo los permisos que necesitan.
- **Aceptación de Contraloría:** la aprobación electrónica en lugar de la firma autógrafa.
- **Búsqueda definitiva de facturas** con CXP. No viaja en el paquete: se crea a mano en producción.
- **Captura en producción:** las claves en API Secrets, la configuración y los niveles de aprobación.
- **Probar en Safari y iPhone reales** la vista de celular.

## 7. Mejoras propuestas

Ideas para siguientes versiones; ninguna está aprobada todavía. El esfuerzo es aproximado: **bajo** (días), **medio** (una a dos semanas) y **alto** (varias semanas o depende de terceros). Es una estimación orientativa, no una cotización.

### Para el día a día

| Mejora | Para qué sirve | Esfuerzo |
|---|---|---|
| **Buscador en el Centro** | Encontrar una factura por folio, proveedor o monto y ver al instante en qué estado y nivel va y quién la tiene. Tesorería ubica rápido la que necesita pagar | Bajo |
| **Factura urgente** | CXP marca una factura como urgente y no espera al lunes: se avisa a los aprobadores en ese momento, se ve con una etiqueta en el Centro y Tesorería recibe un aviso marcado como urgente al autorizarse | Medio |
| **Aprobadas y descartadas, con opción de deshacer** | Una pestaña del Centro con lo que ya se aprobó o descartó y la opción de revertirlo, con su registro en la bitácora. Hoy un error se corrige a mano | Medio |
| **Seguimiento para CXP** | Una vista del Centro con cada factura del concentrado, en qué nivel va, quién la tiene y cuántos días lleva ahí | Bajo |
| **Recordatorios por tiempo de espera** | Si una factura lleva en un nivel más horas de las permitidas, se le recuerda al aprobador; si pasa el doble, se avisa al suplente y a CXP. Ver detalle abajo | Medio |
| **Aviso al suplente** | Que el suplente reciba aviso solo cuando hace falta: cuando el aprobador está marcado como "fuera" (vacaciones) o con los recordatorios. Así no se duplican aprobaciones ni recibe avisos toda la semana | Bajo (después de los recordatorios) |
| **Aviso al cambiar un aprobador** | Si se cambia el aprobador o el suplente de un nivel a media semana, la persona nueva recibe al momento lo que ya tiene pendiente, sin esperar al siguiente aviso | Bajo |
| **Expediente completo** | Que solo entren al concentrado las facturas con XML, PDF y constancia | Por definir con CXP |

### Para TI

| Mejora | Para qué sirve | Esfuerzo |
|---|---|---|
| **Canal de incidencias** | Un canal de Slack solo para TI, donde llega un aviso si el proceso del lunes o del sábado no termina o fallan los avisos. Hoy eso solo queda en el registro de NetSuite | Bajo |

### Cambios de flujo importantes

Cambian cómo se usa la aplicación y requieren una revisión de seguridad antes de hacerse.

| Mejora | Para qué sirve | Esfuerzo |
|---|---|---|
| **Aprobar dentro de Slack** | Botones de Aprobar y Descartar en el mismo mensaje, sin abrir el Centro. Requiere un servicio intermedio en Cloudflare con cuenta de Grupo Vallas | Alto |
| **Asistente con IA en Slack** | Preguntar en lenguaje natural ("¿qué facturas tengo pendientes de USD?"). Solo consulta: nunca aprueba por sí mismo. Hay que definir qué datos puede ver el proveedor de IA y el costo por uso. Depende del servicio en Cloudflare | Alto |
| **Director por área** | Hoy el nivel 1 admite un solo Director para todas las facturas. **Por confirmar:** si el Director de cada área ya aprueba antes en otro flujo de NetSuite, el nivel 1 podría salir de esta aplicación; si no, haría falta saber el área de cada factura y una tabla área → Director | Medio |

### Recordatorios por tiempo de espera: cómo funcionarían

1. Cada nivel tiene sus horas de espera (por ejemplo, 24 h), en un campo que ya existe en la configuración de niveles.
2. Un proceso revisa cada pocas horas qué facturas llevan en su nivel más tiempo del permitido.
3. Primer aviso: mensaje al aprobador ("Tienes 5 facturas esperando desde hace 30 h").
4. Al doble del tiempo: aviso al suplente y al canal de CXP.
5. Por decidir: si cuentan fines de semana y horas no laborales.
