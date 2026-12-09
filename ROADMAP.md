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

Hoy (día/semana/mes), tareas, metas de ahorro con sobres, meal prep, quehaceres recurrentes, listas de compra, hábitos (hacer, reducir, dejar), finanzas (importación del banco, reglas que aprenden, notas, dividir movimientos, gastos compartidos, traspasos entre cuentas, resumen, presupuestos, fijos con detección, previsión de saldo y avisos, tarjeta de crédito, exportar a Excel), copia de seguridad en archivo, texto o por correo (con recordatorio), modo demo, periodos especiales con anclas y «lo mejor del día», historial de lo hecho con resúmenes en Semana y Mes, módulos activables con primeros pasos y diseño de dos paneles en el ordenador.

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
| 6c | Mejoras posibles de la previsión: horizonte de 60/90 días, escenarios ("¿y si compro X?"), gastos anuales repartidos, meses con pagas extra | Idea · de interés para KML (orden por decidir) |
| 6b | Módulos activables y primeros pasos: seis interruptores en Más › Módulos (Hábitos, Tareas, Quehaceres, Listas, Meal prep, Finanzas); ocultar no borra datos; dependencias automáticas (ver abajo). Instalación nueva: primero se eligen los módulos y se recibe un tutorial corto solo de los elegidos; si más adelante se activa un módulo nuevo, se lanza el tutorial de ese módulo. Usuarios actuales: todo activo. Prueba de todas las combinaciones sin errores | Hecho (2026.12.09; probadas las 64 combinaciones) |
| 6d | Cierre de mes centrado en las finanzas (el resumen de la semana queda para quehaceres y hábitos): presupuesto proyectado frente a gastado, meta de ahorro frente a ahorro real (por movimientos y por saldo), ingresos, avisos y cosas por cerrar, con foto congelada del mes. Ver diseño abajo | Hecho (2026.12.10, sin subir) |
| 7 | Tarjeta de crédito como cuenta: cuadre con el extracto, intereses, deuda y avisos | Hecho (2026.11.22; día de corte 2026.11.30.5) |
| 7b | Exportar a Excel: resumen mensual con fórmulas y todas las hojas de finanzas | Hecho (2026.11.29). Pendiente posible: formatos y dashboard (estilos con ExcelJS, luego gráficos nativos) |
| 7c | Importación más robusta: encabezados en inglés, avisos, deshacer, CSV, archivos con otro idioma o fechas, aviso de archivo de otra cuenta | Hecho (hasta 2026.12.02.5) |
| 7d | Uso diario: posponer quehaceres, compartido en el apunte rápido, filtro por importe, ver lo clasificado automáticamente, sugerir fijos, pendientes con prioridad primero, cerrar tandas de meal prep | Hecho (hasta 2026.12.02.5) |
| 7e | Reglas con números en el texto del banco (no fallan en silencio) | Hecho (2026.12.02.6) |
| 7f | Hábitos: mes filtrado por hábito, con resumen, rachas y comparación con el mes anterior; botón «Ver mes» en cada hábito | Hecho (2026.12.03) |
| 7g | Dividir un gasto en varias líneas al apuntarlo (sin esperar al banco) | Hecho (2026.12.05) |
| 7h | «Volver» fijo en las pantallas de detalle y tecla Esc (mejora para PC) | Hecho (2026.12.08) |
| 8a | Planificador, fase 1: periodo especial con avisos a elegir, anclas de la semana, «lo mejor de hoy» y repaso de la semana y del periodo (ver diseño abajo) | Hecho (2026.12.04) |
| 8b | Planificador, fase 2: reparto de quehaceres, hábitos y «quiero hacer» por días y franjas, con la carga de cada día, y propuesta automática que se acepta o se ajusta | Idea · prioridad después de 6d (diseño pendiente) |
| 9 | Según necesidad: IndexedDB cuando el espacio lo pida, copias cifradas con contraseña | Pendiente |
| 10 | Avisos en el móvil (Android, Capacitor): ver diseño abajo | Decidido, después de 6d y 8b |
| 11 | Diseño para PC (uso semanal en Finanzas): menú a la izquierda y dos paneles. Parejas decididas: Movimientos (lista + detalle), Por clasificar (grupos + movimientos), Conciliar (apuntados + candidatos), Presupuestos (categorías + historial), Cuentas e importar (cuentas + resultado), Metas (lista + detalle). Hoy, Tareas, Compras y Hábitos: una columna ancha. Orden: barra lateral + Movimientos y Por clasificar, después Conciliar y Presupuestos | Hecho (2026.12.09): barra lateral, panel de detalle en Movimientos y Por clasificar (con panel del grupo), y dos columnas en Presupuesto (historial), Metas (detalle), Cuentas (importación) y Conciliar. Pendiente posible: pulir con el uso real en el PC |
| 12 | Historial de lo hecho + resumen en Semana y Mes. (1) Tareas › «Ver todas»: tareas hechas y quehaceres (como «Casa») en un solo registro, agrupado por mes y semana con totales, buscador por texto y filtro por área, estrella en prioritarias; las 10 recientes se quedan igual. (2) Semana: resumen «N tareas hechas (X prioritarias)» con desglose por área. (3) Mes: chip «Tareas» con conteo por día, total del mes y desglose por área. Solo cuenta el día en que se hizo; no se marca el retraso; sin metas ni rachas. Orden: 1, 2, 3 | Hecho (2026.12.09; incluye el arreglo de «volver» al mes que estabas viendo) |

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

## Diseño del cierre de mes (6d)

Decidido con KML el 2026.12.08. Es el cierre de las finanzas del mes; el resumen semanal sigue siendo para quehaceres, hábitos y tareas.

**Contenido**
1. **Presupuesto:** por categoría, proyectado (el límite) frente a gastado y diferencia; total del mes arriba; las categorías pasadas se destacan.
2. **Ahorro, meta frente a real.** La meta del mes es lo que reparten las metas más el traspaso fijo a ahorro. El real se muestra de dos formas con nombres distintos:
   - *Ahorro por movimientos:* ingresos menos gastos del mes natural (los traspasos entre cuentas propias no cuentan). Depende de que todo esté clasificado.
   - *Ahorro por saldo:* saldo de las cuentas de ahorro justo antes de esta nómina menos el saldo justo antes de la nómina anterior. Periodo de nómina a nómina, no mes natural. Recoge intereses, traspasos, imprevistos y lo no importado.
   - Si ambas difieren, el cierre indica la «diferencia sin explicar» para detectar lo que falta por importar o clasificar.
   - Comparación con el mes anterior y con la media de 3 meses.
3. **Ingresos:** nómina real frente a la prevista.
4. **Avisos, solo si hay algo que contar:** fijos que cambiaron de importe, deuda o intereses de la tarjeta, cuadre pendiente con la pareja.
5. **Por cerrar:** movimientos por clasificar, apuntados sin conciliar, tarjeta sin cuadrar. Impiden que las cifras sean fiables.
6. **Cerrar mes:** guarda una foto con las cifras de ese mes para compararlas después aunque se reclasifique. Se puede reabrir.

**Cuentas de ahorro:** en cada cuenta se elige si cuenta como ahorro (la cuenta de ahorros, marcada por defecto).

**Captura del saldo:** automática al detectar la nómina (toma el saldo del día anterior a partir de los movimientos importados, que traen el saldo del banco); botón manual «Anotar saldo ahora» si la detección falla o falta importar.

**Dónde sale:** aviso en Hoy los primeros días del mes siguiente («Cierra noviembre») y la pantalla completa dentro de Finanzas.

**Orden decidido:** 6d, después 8b (reparto por días y franjas), después 10 (avisos en el móvil). 6c (previsión ampliada) queda como idea.

## Diseño del planificador (8a)

Objetivo: descansar sin culpa y aun así terminar con la sensación de haber vivido esas semanas. No es un calendario: las citas con hora siguen en el calendario del móvil. Todo dentro de Mi Día, sin app aparte.

**Periodo especial (vacaciones, días libres)**
- Se crea con nombre, fecha de inicio y fin, y un tipo que solo rellena valores por defecto: *Días libres en casa*, *Fuera de la ciudad*, *Personalizado*.
- El usuario elige qué se apaga y qué sigue. Interruptores por periodo:
  - Avisos de tareas vencidas.
  - Hábitos: pausar (los días no cuentan como fallo ni rompen la racha) o seguir en modo suave.
  - Quehaceres: pausar (no se acumulan) o seguir.
  - Meal prep y listas de compra.
  - Resumen del lunes.
  - Recordatorio de copia de seguridad.
  - **Avisos de fijos y de dinero: encendidos por defecto** (el usuario puede apagarlos, pero no se apagan solos).
- Valores por defecto: en casa → quehaceres y meal prep siguen, tareas vencidas y rachas en pausa. Fuera → casi todo en pausa, fijos y dinero encendidos.
- Los días pausados se ven como «descanso» en la vista del mes de hábitos (ya existe el estilo).
- Banner discreto en Hoy: «Periodo especial · día 3 de 21». Se puede acabar antes o alargar.
- Nunca borra ni modifica datos: solo cambia qué se avisa y qué cuenta como fallo.

**Anclas**
- «Lo que quiero que pase esta semana». Sin límite; la app sugiere 2 o 3 (como las prioridades) pero admite las que hagan falta.
- Cada ancla: texto, día opcional (si no lo tiene, queda «en la semana»), hecha/no hecha.
- Se ven en la vista Semana y las del día salen en Hoy. Las no hechas pasan a la semana siguiente o se descartan al cerrar la semana.
- Sin tope de una por día: la carga por día es tema de la fase 8b.

**Lo mejor de hoy**
- Una frase opcional por día, en Hoy. Sin recordatorios insistentes.
- Disponible siempre; en un periodo especial se muestra más a la vista.
- Repaso: al cerrar una semana y al terminar un periodo, lista de las frases, anclas hechas y días libres.

**Datos (todo local, entra en las copias)**
- `S.periods`: id, nombre, tipo, desde, hasta, interruptores.
- `S.anchors`: id, texto, semana, día (opcional), hecha.
- `S.best`: fecha → frase.
- Los datos existentes no cambian; sin periodos ni anclas la app se comporta igual que hoy.

**Pruebas**
- Con periodo activo y sin él: avisos, rachas y quehaceres según los interruptores.
- Fijos y avisos de dinero siguen saliendo.
- Copia y restauración con los datos nuevos.
- Demo con datos ficticios.

## Diseño de avisos en el móvil (10)

Objetivo: notificaciones a la hora exacta sin perder lo de «todo en el dispositivo». No se reescribe la app (React Native descartado): se envuelve la app web actual con **Capacitor** y se usan **notificaciones locales** (las programa el propio móvil, sin servidor). Móvil del usuario: Android.

**Paso 1 · Ajustes de avisos en la app** (funciona también en la web, sin avisar)
- Tipos: fijos y pagos que vencen, quehaceres que tocan, anclas del día, resumen del día, resumen semanal.
- Cada tipo con su hora, y encendido o apagado. Los periodos especiales apagan los tipos que tengan marcados (ya existe el interruptor por tipo).
- Avisos a hora fija (repetición diaria): funcionan sin abrir la app. Avisos que dependen de datos: se calculan al abrir la app y se programan para los próximos días (horizonte limitado; si pasan muchos días sin abrirla pueden quedarse sin renovar).
- Nada de esto envía datos fuera del dispositivo.

**Paso 2 · Envoltorio Capacitor**
- Plugin de notificaciones locales; permiso de notificaciones y de alarmas exactas (Android 12+: el usuario puede retirarlo; la app lo explica y lo pide).
- La app detecta si está dentro del envoltorio; en el navegador sigue como hoy.
- Pruebas con el móvil real: las hace el usuario con la primera versión.

**Paso 3 · APK que se compila solo en GitHub**
- Acción de GitHub que compila el APK cuando se suben cambios; el usuario lo descarga e instala (instalación directa, sin Play Store).
- Coste: 0 €. Opcional: registro de desarrollador de Android (25 USD una vez) por la verificación que Google está introduciendo.
- Considerar: las copias de seguridad y el almacenamiento local de la app envuelta son distintos de los de la versión web (hay que exportar e importar una vez).

**Riesgos conocidos**
- Ahorro de batería de algunos fabricantes puede retrasar avisos; se avisa en los ajustes.
- Datos distintos entre la web y el APK: mantener una sola como principal.

## Fuera de alcance

Sincronización entre dispositivos, varios usuarios, conexión directa con bancos, IA en la nube, entrenamiento y notas generales.

## Criterios para dar una fase por terminada

- Lo que ya funcionaba sigue funcionando (pruebas automáticas superadas).
- Los datos existentes se conservan y la copia de seguridad se puede restaurar.
- La app abre sin conexión.
- Sin errores en consola.

- Hecho (2026.11.22): tarjeta de crédito como cuenta, cuadre mensual con el extracto, bloque de deuda y avisos. Pendiente posible: leer el PDF del extracto para autocompletar el cuadre.
