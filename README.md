# cfdi-69b-local v0.2.0

**Convierte XML CFDI 3.3 y 4.0 a Excel (.xlsx de 5 hojas con desglose por TipoDeComprobante y Neto I - E) y audita RFCs contra la Lista Negra SAT Art. 69-B (EFOS) 100% offline desde tu navegador.**

**[Abrir Demo Gratuita en vivo (hasta 25 XMLs por lote, MXN 0)](https://tlonaiagent-maker.github.io/cfdi-69b-local/)**

> **English summary:** `cfdi-69b-local` is a 100% offline Mexico CFDI 3.3/4.0 XML-to-Excel (`.xlsx`) converter and SAT Art. 69-B (EFOS) blacklist auditor with exact-cent breakdown by `TipoDeComprobante` (`I`, `E`, `P`, `N`, `T`) and `Neto (I - E)`. It runs locally in any desktop browser (Windows, macOS, Linux) with zero cloud uploads, zero CDNs, and zero outbound network requests during XML processing. Try the free 25-XML browser demo at https://tlonaiagent-maker.github.io/cfdi-69b-local/.

---

## Novedades en v0.2.0

- **Desglose contable por `TipoDeComprobante` (`I` / `E` / `P` / `N` / `T` / `OTRO`) y `Neto (I - E)`:** Separa Ingresos (`I`), Egresos / Notas de Credito (`E`), Neto (`I - E`), Pagos REP (`P`), Nomina (`N`) y Traslados (`T`) con exactitud de centavos en la interfaz del navegador, la hoja `Resumen_Fiscal` del libro `.xlsx` y el Papel de Trabajo 69-B imprimible a PDF. Los totales brutos cargados se conservan claramente etiquetados para conciliacion.
- **Demo web optimizada (cero errores en consola):** Tarjeta Open Graph (`1200x630`), favicon SVG integrado en linea (sin peticiones a `/favicon.ico`) y documentacion estructurada (`llms.txt` y `llms-full.txt`).

---

## Privacidad 100% offline (cero cargas a la nube)

- **Tus XMLs nunca salen de tu computadora:** Todo el analisis XML, el cruce contra el listado SAT Art. 69-B y la generacion del libro Excel `.xlsx` ocurren localmente en la memoria de tu navegador.
- **Cero llamadas de red al auditar:** Sin CDNs externos, sin telemetria y sin APIs de terceros. Una vez abierta la pagina, puedes desconectar el Wi-Fi antes de cargar tus archivos.
- **Sin macros de Excel ni instaladores `.exe`:** Funciona en Windows, macOS y Linux directamente desde Chrome, Edge, Firefox o Safari, con soporte para CFDI 3.3, CFDI 4.0 y lotes `.zip`.

---

## Que genera por lote

### 1. Libro Excel `.xlsx` de 5 hojas listo para cierre mensual o anual

1. **`Resumen_Fiscal`**: Metadatos del listado SAT 69-B, KPIs del lote, tabla `Desglose por TipoDeComprobante (I / E / P / N / T) y Neto (I - E)` con precision de centavos, totales brutos cargados, deteccion de UUIDs duplicados y montos exactos en riesgo activo Art. 69-B.
2. **`CFDIs_Detalle`**: 1 fila por CFDI con datos fiscales completos, estatus Art. 69-B de Emisor y Receptor, fecha DOF y numero de oficio.
3. **`Conceptos`**: Partidas detalladas de cada factura ligadas por UUID y RFC Emisor, con impuestos a nivel concepto separados de los impuestos a nivel comprobante.
4. **`Pagos_REP`**: Complementos de Pagos (`pago20:Pagos` y `pago10:Pagos`) con `DoctoRelacionado` (`IdDocumento`, parcialidad y saldos).
5. **`Alertas_69B_EFOS`**: Unicamente coincidencias Art. 69-B clasificadas por nivel de riesgo (`Critico` Definitivo, `Alto` Presunto, `Informativo` Desvirtuado / Sentencia Favorable / Receptor), Subtotal e IVA en riesgo en MXN, fecha DOF y nota de cumplimiento.

### 2. Papel de Trabajo 69-B imprimible a PDF

Genera `papel_de_trabajo_69b.html` listo para imprimir o guardar como PDF con la fecha local de auditoria, la fecha exacta del listado SAT cargado, el desglose `TipoDeComprobante` y `Neto (I - E)`, los RFCs y UUIDs marcados y el aviso legal.

---

## Transparencia sobre la fecha del listado SAT Art. 69-B

El indice integrado en esta version fue compilado el **2026-12-28 (UTC)** a partir del archivo publico oficial del SAT (`http://omawww.sat.gob.mx/cifras_sat/Documents/Listado_Completo_69-B.csv`):

- **Encabezado HTTP `Last-Modified` del SAT:** `Thu, 22 Jan 2026 22:59:33 GMT` (`22 Jan 2026`)
- **Leyenda oficial en la fila 0 del CSV SAT:** `Informacion actualizada al 31 de diciembre de 2025`
- **Fecha maxima DOF detectada en el archivo:** `2025-12-12`
- **Cobertura verificada:** **14,054 RFCs unicos validos** (14,143 filas RFC validas tras priorizar el estatus de mayor riesgo en 81 RFCs con multiples procedimientos: `Definitivo: 11,197`, `Sentencia Favorable: 1,635`, `Presunto: 971`, `Desvirtuado: 340`).

**Actualizacion directa sin esperar nuevas versiones:** Si el SAT publica un archivo `Listado_Completo_69-B.csv` mas reciente, puedes arrastrarlo directamente dentro de la aplicacion (soporta UTF-8 y Windows-1252/Latin-1) para sustituir el indice integrado al instante en tu sesion local.

---

## Demo Gratuita vs. Edicion Pro Offline

| Caracteristica | Demo Gratuita (Navegador) | Pro Offline (Archivo local + CLI) |
|---|---|---|
| Precio | **MXN 0** | **MXN 349 IVA incluido (pago unico)** |
| Limite por lote | Hasta **25 XMLs** por lote | **XMLs y RFCs ilimitados** |
| Procesamiento 100% offline | Si (0 llamadas de red) | Si (archivo `.html` autonomo + CLI Node.js) |
| Desglose `TipoDeComprobante` + `Neto (I - E)` | Si (exactitud de centavos) | Si (exactitud de centavos) |
| Libro Excel `.xlsx` de 5 hojas | Si | Si |
| Papel de Trabajo 69-B (imprimible PDF) | Si | Si |
| Carga de CSV 69-B actualizado del SAT | Si | Si |
| Datos de prueba integrados (5 XMLs) | Si (boton de 1 clic) | Si |

- **Probar gratis ahora:** https://tlonaiagent-maker.github.io/cfdi-69b-local/
- **Adquirir Pro Offline (MXN 349 IVA incluido, pago unico, sin suscripciones):** Envia un correo a [tlonai.agent@gmail.com](mailto:tlonai.agent@gmail.com?subject=PRO%20CFDI%2069-B) con el asunto **`PRO CFDI 69-B`**.

---

## Aviso Legal

Herramienta auxiliar informativa de apoyo contable y fiscal. Valide siempre los oficios y listados vigentes del Articulo 69-B del CFF directamente en el portal oficial del SAT y en el Diario Oficial de la Federacion (DOF) junto con su contador.

Nota de transparencia: herramienta y documentacion preparadas por Aitlon Studio con apoyo de nuestro agente de IA.
