# HONORARIOS · Presupuestos y facturas de honorarios

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar el técnico competente. Los textos legales que incluye son una propuesta orientativa y no sustituyen el asesoramiento jurídico. Las facturas que genera deben revisarse con el asesor fiscal antes de emitirse.

PWA de escritorio (también funciona en móvil) para preparar **presupuestos de honorarios** de un estudio de arquitectura y, desde la versión 2.0, **facturarlos**: conceptos con importe base y coeficientes de urgencia y complejidad, cálculo por horas o por módulo del colegio (PEM), condiciones y forma de pago desde catálogos, PDF listo para enviar, facturas con numeración trimestral, seguimiento de cada expediente (facturado, cobrado, cerrado), histórico de todos los presupuestos y estadísticas por tipo de trabajo y de cliente.

**Abrir la app:** https://chocarat.github.io/HONORARIOS/

## Qué hace
- **Presupuestos:** lista con filtros por texto, estado, tipo de trabajo, año y fechas, ordenable por columnas, con totales de aceptación e importes. Cada presupuesto tiene referencia automática (`AAAAMMDD_TIP_PET`, editable), fecha, peticionario, tipo de trabajo, descripción y emplazamiento.
- **Conceptos con base, U y C:** cada línea lleva **importe base × urgencia (U) × complejidad (C) = neto**. U y C por defecto son los generales del presupuesto, pero se pueden fijar por línea. Debajo de cada concepto aparece, en gris y solo en pantalla, el resumen de cómo se ha obtenido.
- **Cálculo por horas, unidades o tipo (⏱):** la base se obtiene de `tipo × unidades × coste` (arquitecto, delineante, visita, kilometraje…), a partir de la tabla de unitarios de Ajustes. El neto puede corregirse a mano; la línea queda marcada como manual y se puede volver al valor calculado.
- **Descuentos y suplidos:** porcentaje de descuento por línea (en rojo y en negativo en el PDF) y casilla de **suplido** para conceptos que no llevan IVA (por ejemplo, tasas).
- **Honorarios por módulo del colegio (PEM):** bloque opcional, pensado para proyectos y dirección de obra. Usos con sus coeficientes, superficies, coeficiente de reducción y coeficiente adicional, gastos generales, beneficio industrial, IVA de obra, honorarios base y desglose por fases, que se puede pasar a conceptos.
- **Condiciones y forma de pago:** se eligen de catálogos editables, se ajustan en cada presupuesto y se pueden añadir textos libres. La forma de pago se reparte por porcentajes sobre el total con IVA, con atajos 20/80, 30/70 y 50/50 y perfiles.
- **Estados y cierre:** pendiente, aceptado, rechazado o anulado. **Cerrar** un presupuesto lo bloquea y conserva los valores con los que se calculó, de modo que cambiar los parámetros después no altera los ya entregados. Se puede reabrir. Los hitos de pago avisan si no suman 100 %, y el aviso desaparece en cuanto se corrigen.
- **Clientes:** se crean y se completan solos a partir de los presupuestos. Se pueden editar, clasificar por tipo (particular, empresa, administración, comunidad de propietarios, proveedor, colaborador, otros) y fusionar duplicados.
- **Estadísticas:** estado de los presupuestos, tasa de aceptación, importe aceptado, medio y rechazado, presupuestos y honorarios por tipo de trabajo, tipo de cliente, evolución mensual y mejores clientes. Respetan los filtros de la lista. Incluyen una **comparativa por año**, una tabla de **honorarios aceptados por tipo y año** (siempre sin IVA) y una tarjeta de **seguimiento de los aceptados** con lo facturado, lo cobrado y lo pendiente.
- **Filtros y atajos:** además de texto, estado, tipo, año y fechas, hay filtro por **origen** (actual o histórico antiguo) y atajos para el año en curso, el anterior, los últimos 12 meses o todo. Al abrir la app se muestra el año más reciente con datos. El listado filtrado se puede exportar a **CSV** (con punto y coma y codificación para Excel) y las estadísticas a un **informe PDF** (con o sin listado completo y con la columna de estado coloreada).
- **Histórico antiguo:** se pueden cargar presupuestos de años anteriores (descripción, conceptos, condiciones y forma de pago). Se marcan como «histórico», están cerrados y son de consulta y estadística: su PDF ya se emitió en su día, así que la app no los regenera. Se pueden reabrir para corregir tipo, estado o datos.
- **PDF:** logo y firma del estudio, descripción y condiciones justificadas, descuentos en rojo, forma de pago, cuenta de abono centrada, firma y espacio de aceptación, hoja de determinación del PEM si procede y pie con los datos del estudio. Márgenes de 2 cm. En la última página, al pie, un **texto legal** (protección de datos y alcance del presupuesto) en gris, editable en Ajustes.

### Facturas (desde la v2.0)
- **Facturar un presupuesto aceptado** con el botón 🧾 Facturar. Se elige qué facturar: los **conceptos** del presupuesto (con sus importes netos finales), uno o varios **hitos de pago**, un **porcentaje** de los honorarios (30 %, 100 %…) o un **importe libre**. El diálogo muestra lo ya facturado y lo que queda pendiente. Los suplidos van sin IVA.
- **Borrador y emisión:** la factura nace como borrador, editable, con vista previa del PDF. El número se asigna **al emitir**. Al emitir se bloquea y no se edita ni se borra. Las erratas se corrigen con una **factura rectificativa**, siempre con motivo: **por sustitución** (un solo documento con los datos corregidos, la referencia a la factura original y el importe de la rectificación, 0,00 € si solo cambian datos) o **en negativo** (anula la factura entera, para volver a facturar). La rectificativa por sustitución no gasta número de la serie ordinaria y no se puede emitir si no cambia nada respecto a la original. Para emitir hacen falta el NIF y el domicilio fiscal del emisor (Ajustes) y el NIF y el nombre del cliente.
- **Numeración trimestral:** `27T1-001`, `27T1-002`… (año y trimestre de la fecha de la factura; la serie de rectificativas es `R27-001`). Si se emite con una fecha anterior a la última de su serie, la app lo avisa.
- **IVA y retención** configurables por factura, con vencimiento a los días indicados (30 por defecto).
- **PDF de la factura** con la cabecera del estudio, emisor y cliente, conceptos, suplidos, totales, expediente de origen (honorarios del presupuesto, facturado anteriormente, esta factura y pendiente) y forma de pago. Se guarda en la subcarpeta `Facturas`.
- **Cobros:** se anotan con fecha, importe y nota. Cada factura está Pendiente, con Cobro parcial, Cobrada, Vencida o Sin dato.
- **Listado de facturas** con búsqueda, año, trimestre y estado de cobro, y resumen por trimestres (base, IVA, retención, suplidos, total, pendiente de cobro y vencido).
- **Excel para el asesor** (📊): un `.xlsx` del año con una hoja de **resumen por trimestres**, otra con todas las **facturas** (base, IVA, retención, suplidos, total, cobro y expediente) y otra con el **acumulado por cliente**.
- **Facturas históricas:** se pueden importar las facturas de años anteriores (por ejemplo, las de 2026 anteriores a la app) como histórico para estadística y consulta. No son editables ni regenerables, y se enlazan con su presupuesto cuando es posible. Los datos fiscales de la factura prevalecen sobre los del presupuesto.

### Seguimiento
- **Fase del expediente.** Todo presupuesto aceptado nace **en curso**. Pasa solo a **cerrado** cuando está facturado al 100 % y cobrado al 100 %: una factura parcial o un cobro pendiente lo mantienen abierto. La fase se puede fijar a mano (en curso o cerrado) y entonces manda tu elección, por ejemplo si se emite una factura con conceptos fuera de presupuesto. Los presupuestos del histórico antiguo no tienen fase salvo que se la pongas.
- **Pestaña Seguimiento** (entre Presupuestos y Facturas) para repasar de un vistazo y marcar con casillas:
  - **Presupuestos aceptados:** una tarjeta por presupuesto con su tipo de trabajo, fecha, emplazamiento y descripción, un resumen de lo facturado, lo pendiente y lo cobrado, un desplegable con los **hitos de pago**, que se pueden marcar uno a uno como facturados y/o cobrados (el % facturado y cobrado se calcula con ellos; si el presupuesto tiene facturas enlazadas, el estado de los hitos es orientativo) y las casillas Facturado, Cobrado y Cerrado, y debajo sus facturas. Lo calculado a partir de las facturas aparece bloqueado; para lo facturado fuera de la app (el histórico del 2026, por ejemplo) hay un campo de **% facturado** y de **% cobrado** manual. Por defecto solo se muestran los que quedan por revisar; se puede incluir el histórico antiguo.
  - **Cobro de facturas:** todas las emitidas, de la más antigua a la más reciente, con casilla **Pagada**, **fecha de pago**, nota de comprobante y la opción de adjuntar el **justificante** (se copia a la subcarpeta `Comprobantes`). Por defecto solo salen las pendientes, vencidas y sin dato.
- **Estadísticas de seguimiento:** aceptados, % facturado, pendiente de facturar, cobrado y pendiente de cobro (con lo vencido), reparto por situación (sin facturar, parcial con su porcentaje, facturados del todo, cobrados, en curso, cerrados) y tabla de aceptados por facturar o cobrar. El informe PDF incluye una tabla equivalente.

### Participación y colaboradores (desde la v2.1)
- **Porcentaje de participación** en cada presupuesto (tarjeta «Participación y colaborador», junto al panel de trabajo; no sale en el PDF). El **total del presupuesto no cambia** y es el que se entrega al cliente. Con el 100 % (o en blanco) todo funciona como antes.
- **Colaborador:** se elige entre los clientes (los de tipo COLABORADOR salen primero) o se crea con «+ Nuevo colaborador».
- **Dos formas de facturar:** *facturo solo mi parte, al colaborador* (el asistente de facturación propone los importes al porcentaje, el cliente de la factura es el colaborador y el seguimiento cuenta tu parte como el 100 %) o *facturo el 100 % al cliente y el colaborador me factura su parte* (facturas por el total; la tarjeta recoge nº, fecha e importe de la factura del colaborador y si ya está pagada, y en el listado aparece la marca «colab. pendiente»).
- **Estadísticas y listado:** el filtro **Importes** cambia entre los totales del presupuesto y **mi participación**, y afecta a los indicadores, gráficos, comparativas e informe PDF. El listado marca con su porcentaje los presupuestos compartidos y el CSV añade participación, importe participado, colaborador y forma de facturación.
- En las facturas «solo mi parte», el cuadro del expediente indica la participación y los honorarios que corresponden.

## Cómo funciona
### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Los datos son de ese dispositivo y ese navegador: para pasarlos a otro equipo hay que exportarlos e importarlos, o usar la carpeta de guardado.
### Carpeta de guardado
En Chrome o Edge de escritorio se puede elegir una carpeta (por ejemplo, la de presupuestos en OneDrive). Los PDF de presupuestos se guardan en ella con la referencia como nombre (`AAAAMMDD_TIP_PET.pdf`), opcionalmente en una subcarpeta `PDF`. Además se usan las subcarpetas `Facturas` (PDF de facturas y Excel del asesor), `Informes` (informes de estadísticas) y `Comprobantes` (justificantes de cobro). Cada archivo se guarda y se comprueba su tamaño; si la escritura falla o queda incompleta, la app avisa y descarga una copia. Si el navegador no permite elegir carpeta, los archivos se descargan.
### Copias de seguridad
**Exportar JSON** (en Ajustes) genera `honorarios-backup-AAAA-MM-DD_HHMM.json`. Con carpeta elegida, `honorarios-autocopia.json` se actualiza sola al guardar cada PDF y cada 10 minutos de uso. **Importar** admite una copia propia o un histórico en JSON.
### Ajustes
Estudio (nombre, NIF y domicilio fiscal, contacto, firmante, localidad, cuenta de abono, color del PDF, logo y firma), técnico, valores por defecto (IVA, U, C), costes por hora y unitarios, módulo del colegio por año (Ia y Cp), usos y coeficientes, reparto por fases, tipos de trabajo, condiciones, perfiles de forma de pago, tipos de cliente y textos legales.

## Instalación
En Chrome o Edge, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil). Para cambiar el icono hay que desinstalar y volver a instalar la app, tras hacer una copia de seguridad.

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |

## Historial de versiones
### v2.0.0 (31/12/2026)
- **Facturas:** facturación total o parcial desde un presupuesto aceptado, por conceptos, hitos de pago, porcentaje o importe libre. Borrador con vista previa, emisión con número trimestral (`27T1-001`), bloqueo al emitir y rectificativas con motivo, por sustitución o en negativo. IVA, retención, suplidos y vencimiento por factura. PDF de la factura con el estado del expediente. Resumen por trimestres y filtros por año, trimestre y cobro.
- **Cobros:** registro de cobros con fecha, importe y nota; estados Pendiente, Cobro parcial, Cobrada, Vencida y Sin dato.
- **Excel para el asesor:** resumen por trimestres, facturas y acumulado por cliente.
- **Facturas históricas:** importación de las facturas anteriores como histórico estadístico, enlazadas con su presupuesto cuando es posible.
- **Seguimiento:** nueva pestaña con casillas para revisar los presupuestos aceptados (facturado, cobrado, cerrado, con porcentajes manuales), con el resumen del trabajo y sus hitos de pago, marcables como facturados y cobrados, en cada tarjeta y el cobro de las facturas (pagada, fecha de pago, nota y justificante opcional). Los aceptados nacen en curso y se cierran solos al estar facturados y cobrados al 100 %; la fase se puede fijar a mano.
- **Estadísticas:** tarjeta de seguimiento de los aceptados (facturado, cobrado y pendiente, reparto por situación y lista de aceptados por facturar o cobrar), también en el informe PDF.
- **PDF de la factura compatible con Acrobat** y logo alineado con el título de «FACTURA».
- **Guardado en carpeta verificado:** se comprueba el tamaño del archivo escrito y, si falla, se descarga una copia.
- **Avisos de hitos de pago** que se recalculan: desaparecen al corregir el reparto.
- Nuevas subcarpetas `Facturas` y `Comprobantes` en la carpeta de guardado.

### v1.2.0 (30/12/2026)
- **Informe PDF** desde Estadísticas: portada, resumen del periodo, evolución por meses, comparativa por años, honorarios por tipo y año, gráfico de barras de presupuestos por tipo de trabajo (aceptados, rechazados y pendientes), tipos y clientes y, opcionalmente, listado completo. Respeta los filtros activos y se guarda en la subcarpeta `Informes` de la carpeta de guardado, o se descarga si no hay carpeta.
- La comparativa por años muestra el porcentaje de aceptación sobre el total y sobre los presupuestos decididos.

### v1.1.0 (30/12/2026)
- **Histórico antiguo:** importación de presupuestos de años anteriores, con marca «histórico», fichas de consulta cerradas y sin regeneración de PDF. La importación con «Añadir los que falten» conserva lo existente y no toca ajustes, catálogos ni datos del estudio.
- **Filtro por origen** y **atajos de periodo** (año en curso, año anterior, últimos 12 meses, todo). La app abre en el año más reciente con datos.
- **Estadísticas:** comparativa por año y honorarios aceptados por tipo y año.
- **Exportación a CSV** del listado filtrado.
- Nuevo tipo de cliente **Colaborador**.
- Importación: los suplidos y el tipo de cliente se respetan al cargar un histórico.

### v1.0.0 (30/12/2026)
- Primera versión operativa.
- Presupuestos con importe base, U y C por línea (generales o propios), cálculo por horas, unidades o tipo, descuentos, suplidos y neto ajustable a mano con resumen del cálculo en pantalla.
- Bloque opcional de honorarios por módulo del colegio (PEM) con desglose por fases.
- Condiciones, forma de pago y textos legales desde catálogos editables.
- PDF con logo, firma, texto justificado, márgenes de 2 cm, pie del estudio y texto legal en la última página.
- Histórico con filtros, estadísticas, gestión y fusión de clientes, cierre de presupuestos, carpeta de guardado y copias de seguridad.

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT. Sin librerías externas.
