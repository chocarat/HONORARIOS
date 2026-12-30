# HONORARIOS · Presupuestos de honorarios

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar el técnico competente. Los textos legales que incluye son una propuesta orientativa y no sustituyen el asesoramiento jurídico.

PWA de escritorio (también funciona en móvil) para preparar **presupuestos de honorarios** de un estudio de arquitectura: conceptos con importe base y coeficientes de urgencia y complejidad, cálculo por horas o por módulo del colegio (PEM), condiciones y forma de pago desde catálogos, PDF listo para enviar, histórico de todos los presupuestos y estadísticas por tipo de trabajo y de cliente.

**Abrir la app:** https://chocarat.github.io/HONORARIOS/

## Qué hace
- **Presupuestos:** lista con filtros por texto, estado, tipo de trabajo, año y fechas, ordenable por columnas, con totales de aceptación e importes. Cada presupuesto tiene referencia automática (`AAAAMMDD_TIP_PET`, editable), fecha, peticionario, tipo de trabajo, descripción y emplazamiento.
- **Conceptos con base, U y C:** cada línea lleva **importe base × urgencia (U) × complejidad (C) = neto**. U y C por defecto son los generales del presupuesto, pero se pueden fijar por línea. Debajo de cada concepto aparece, en gris y solo en pantalla, el resumen de cómo se ha obtenido.
- **Cálculo por horas, unidades o tipo (⏱):** la base se obtiene de `tipo × unidades × coste` (arquitecto, delineante, visita, kilometraje…), a partir de la tabla de unitarios de Ajustes. El neto puede corregirse a mano; la línea queda marcada como manual y se puede volver al valor calculado.
- **Descuentos y suplidos:** porcentaje de descuento por línea (en rojo y en negativo en el PDF) y casilla de **suplido** para conceptos que no llevan IVA (por ejemplo, tasas).
- **Honorarios por módulo del colegio (PEM):** bloque opcional, pensado para proyectos y dirección de obra. Usos con sus coeficientes, superficies, coeficiente de reducción y coeficiente adicional, gastos generales, beneficio industrial, IVA de obra, honorarios base y desglose por fases, que se puede pasar a conceptos.
- **Condiciones y forma de pago:** se eligen de catálogos editables, se ajustan en cada presupuesto y se pueden añadir textos libres. La forma de pago se reparte por porcentajes sobre el total con IVA, con atajos 20/80, 30/70 y 50/50 y perfiles.
- **Estados y cierre:** pendiente, aceptado, rechazado o anulado. **Cerrar** un presupuesto lo bloquea y conserva los valores con los que se calculó, de modo que cambiar los parámetros después no altera los ya entregados. Se puede reabrir.
- **Clientes:** se crean y se completan solos a partir de los presupuestos. Se pueden editar, clasificar por tipo (particular, empresa, administración, comunidad de propietarios, proveedor, colaborador, otros) y fusionar duplicados.
- **Estadísticas:** estado de los presupuestos, tasa de aceptación, importe aceptado, medio y rechazado, presupuestos y honorarios por tipo de trabajo, tipo de cliente, evolución mensual y mejores clientes. Respetan los filtros de la lista. Incluyen una **comparativa por año** y una tabla de **honorarios aceptados por tipo y año**, siempre sin IVA.
- **Filtros y atajos:** además de texto, estado, tipo, año y fechas, hay filtro por **origen** (actual o histórico antiguo) y atajos para el año en curso, el anterior, los últimos 12 meses o todo. Al abrir la app se muestra el año más reciente con datos. El listado filtrado se puede exportar a **CSV** y las estadísticas a un **informe PDF** (con o sin listado completo, con la columna de estado coloreada) (con punto y coma y codificación para Excel).
- **Histórico antiguo:** se pueden cargar presupuestos de años anteriores (descripción, conceptos, condiciones y forma de pago). Se marcan como «histórico», están cerrados y son de consulta y estadística: su PDF ya se emitió en su día, así que la app no los regenera. Se pueden reabrir para corregir tipo, estado o datos.
- **PDF:** logo y firma del estudio, descripción y condiciones justificadas, descuentos en rojo, forma de pago, cuenta de abono centrada, firma y espacio de aceptación, hoja de determinación del PEM si procede y pie con los datos del estudio. Márgenes de 2 cm. En la última página, al pie, un **texto legal** (protección de datos y alcance del presupuesto) en gris, editable en Ajustes.

## Cómo funciona
### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Los datos son de ese dispositivo y ese navegador: para pasarlos a otro equipo hay que exportarlos e importarlos, o usar la carpeta de guardado.
### Carpeta de guardado
En Chrome o Edge de escritorio se puede elegir una carpeta (por ejemplo, la de presupuestos en OneDrive). Los PDF se guardan en ella con la referencia como nombre (`AAAAMMDD_TIP_PET.pdf`), opcionalmente en una subcarpeta `PDF`. Si el navegador no permite elegir carpeta, los PDF se descargan.
### Copias de seguridad
**Exportar JSON** (en Ajustes) genera `honorarios-backup-AAAA-MM-DD_HHMM.json`. Con carpeta elegida, `honorarios-autocopia.json` se actualiza sola al guardar cada PDF y cada 10 minutos de uso. **Importar** admite una copia propia o un histórico en JSON.
### Ajustes
Estudio (nombre, contacto, firmante, localidad, cuenta de abono, color del PDF, logo y firma), técnico, valores por defecto (IVA, U, C), costes por hora y unitarios, módulo del colegio por año (Ia y Cp), usos y coeficientes, reparto por fases, tipos de trabajo, condiciones, perfiles de forma de pago, tipos de cliente y textos legales.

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
### v1.2.0 (30/12/2026)
- **Informe PDF** desde Estadísticas: portada, resumen del periodo, evolución por meses, comparativa por años, honorarios por tipo y año, gráfico de barras de presupuestos por tipo de trabajo (aceptados, rechazados y pendientes), tipos y clientes y, opcionalmente, listado completo. Respeta los filtros activos y se guarda en la subcarpeta `Informes` de la carpeta de intercambio, o se descarga si no hay carpeta.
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
