# Mi Día · Roadmap

App personal de organización diaria y finanzas. Un solo usuario, sin servidor, sin conexión obligatoria. Los datos viven solo en el dispositivo.

## Principios

- **Privacidad:** ningún dato personal sale del dispositivo. Sin analítica, sin APIs externas, sin nube.
- **Offline:** la app abre y funciona sin internet. Todos los recursos (fuentes, lector de Excel) se sirven desde el propio proyecto.
- **Integridad financiera:**
  - El saldo de una cuenta es dinero real; los sobres de ahorro son asignaciones de ese dinero, no dinero extra.
  - Un traspaso entre cuentas propias no es ingreso ni gasto.
  - En gastos compartidos se distingue lo pagado, la parte de cada uno, lo pendiente y lo liquidado.
  - Un presupuesto nunca crea movimientos bancarios.
  - Las clasificaciones automáticas se pueden revisar; los movimientos importados no se modifican en silencio.
- **Actualizaciones seguras:** ninguna actualización borra datos. Copia de seguridad antes de cada cambio importante.
- **Simplicidad:** pocos archivos, sin frameworks. Solo se añade lo que se usa.

## Estado actual

Hoy (día/semana/mes), tareas, metas de ahorro con sobres, meal prep, quehaceres recurrentes, listas de compra, hábitos (hacer, reducir, dejar), finanzas (importación del banco, reglas que aprenden, notas, dividir movimientos, gastos compartidos, traspasos entre cuentas, resumen, presupuestos, fijos con detección, previsión de saldo y avisos, tarjeta de crédito, exportar a Excel), copia de seguridad en archivo, texto o por correo (con recordatorio), modo demo.

## Fases

| # | Fase | Estado |
|---|------|--------|
| 1 | Base técnica ligera: fuentes locales, apertura sin conexión, versión, aviso de actualización, copia en archivo, indicador de espacio | Hecho |
| 2 | Mejoras de uso: notas en movimientos, editar elementos de listas, ordenar "Por clasificar" y ver el día | Hecho |
| 3 | Finanzas 2.0: dividir movimientos, gastos compartidos (informativo, sin deudas), traspasos emparejados entre cuentas | Hecho |
| 3b | Gastos recurrentes y suscripciones: detección, emparejamiento con el banco, aviso de cambio de importe | Hecho (2026.11.21) |
| 4 | Metas: sobres dentro de la cuenta de ahorro, reparto mensual, tareas por meta, plantillas, viajes con plan frente a lo gastado | Hecho |
| 5 | Meal prep: ingredientes con precios por tienda, recetas con coste por ración, plan semanal a lista de compra, ahorro frente a comer fuera | Hecho |
| 5b | Rescatado de la idea original: resumen semanal, prioridades, gasto rápido con conciliación | Hecho |
| 5d | Modo demo con perfil ficticio para enseñar la app (en la misma app, almacenamiento aparte) | Hecho |
| 5e | Copia por correo con recordatorio, buscador y edición de reglas | Hecho (2026.11.19.1) |
| 5f | Resumen semanal por balance de categoría; meal prep con desayunos | Hecho (2026.11.19.2) |
| 5c | Efectivo como "caja chica" (el retiro de cajero es un traspaso, no un gasto) | Pendiente |
| 6 | Previsión de flujo de caja a 30 días, «libre hasta la nómina» con nómina de fecha variable, mínimo de seguridad en € o %, avisos en Hoy | Hecho (2026.11.21) |
| 6c | Mejoras posibles de la previsión: horizonte de 60/90 días, escenarios ("¿y si compro X?"), gastos anuales repartidos, meses con pagas extra | Idea |
| 6b | Módulos activables y primeros pasos (decidido, sin prioridad aún): seis interruptores en Más › Módulos (Hábitos, Tareas, Quehaceres, Listas, Meal prep, Finanzas); ocultar no borra datos; dependencias automáticas (ver abajo). Instalación nueva: primero se eligen los módulos y se recibe un tutorial corto solo de los elegidos; si más adelante se activa un módulo nuevo, se lanza el tutorial de ese módulo. Usuarios actuales: todo activo. Prueba de todas las combinaciones sin errores | Decidido, pendiente |
| 6d | Cierre de mes en Hoy (idea, esperar al cierre real de noviembre): balance y ahorro frente a mes anterior y media de 3 meses, presupuesto pasado/sobrante, cosas por cerrar; solo si hay algo que contar: nómina vs prevista, fijos que cambian, tarjeta, cuadre de pareja | Idea |
| 7 | Tarjeta de crédito como cuenta: cuadre con el extracto, intereses, deuda y avisos | Hecho (2026.11.22; día de corte 2026.11.30.5) |
| 7b | Exportar a Excel: resumen mensual con fórmulas y todas las hojas de finanzas | Hecho (2026.11.29). Pendiente posible: formatos y dashboard (estilos con ExcelJS, luego gráficos nativos) |
| 7c | Importación más robusta: encabezados en inglés, avisos, deshacer, CSV, archivos con otro idioma o fechas, aviso de archivo de otra cuenta | Hecho (hasta 2026.12.02.5) |
| 7d | Uso diario: posponer quehaceres, compartido en el apunte rápido, filtro por importe, ver lo clasificado automáticamente, sugerir fijos, pendientes con prioridad primero, cerrar tandas de meal prep | Hecho (hasta 2026.12.02.5) |
| 7e | Reglas con números en el texto del banco (no fallan en silencio) | Hecho (2026.12.02.6, sin subir) |
| 7f | Hábitos: mes filtrado por hábito, con resumen, rachas y comparación con el mes anterior; botón «Ver mes» en cada hábito | Hecho (2026.12.03, sin subir) |
| 9 | Según necesidad: IndexedDB cuando el espacio lo pida, copias cifradas con contraseña | Pendiente |

## Dependencias entre módulos

Para el interruptor de módulos (6b). Ocultar solo afecta a lo que se ve; los datos se conservan y entran en las copias de seguridad.

- **Hábitos, Quehaceres:** independientes. Solo afectan a su sección y su píldora en Hoy.
- **Tareas:** independiente. Quehaceres y Tareas comparten pestaña, que desaparece solo si se ocultan las dos. Las tareas creadas dentro de una meta siguen en la meta aunque Tareas esté oculto, pero no salen en Hoy.
- **Listas de compra:** independiente, pero Meal prep escribe en ellas.
- **Meal prep:** necesita Listas (ingredientes a la lista). Si se oculta Listas, se oculta Meal prep con un aviso.
- **Finanzas:** independiente. Incluye Metas, Fijos, Previsión, Presupuestos, tarjeta y exportar a Excel. Al ocultarla desaparecen también la tarjeta Dinero, «+ Apuntar un gasto», los avisos y los banners de Hoy.
- **Metas:** dentro de Finanzas; se ocultan con ella.
- **Resumen semanal y franja de Hoy:** mezclan módulos; cada bloque debe comprobar que su módulo está activo.
- **Demo y copias:** el demo respeta los módulos elegidos; las copias incluyen siempre todos los datos.

## Fuera de alcance

Sincronización entre dispositivos, varios usuarios, conexión directa con bancos, IA en la nube, entrenamiento y notas generales.

## Criterios para dar una fase por terminada

- Lo que ya funcionaba sigue funcionando (pruebas automáticas superadas).
- Los datos existentes se conservan y la copia de seguridad se puede restaurar.
- La app abre sin conexión.
- Sin errores en consola.

- Hecho (2026.11.22): tarjeta de crédito como cuenta, cuadre mensual con el extracto, bloque de deuda y avisos. Pendiente posible: leer el PDF del extracto para autocompletar el cuadre.
