# cfdi-69b-local v0.2.1

**Convierte XML CFDI 3.3 y 4.0 a Excel (.xlsx de 5 hojas con desglose por TipoDeComprobante y Neto I - E) y audita RFCs contra la Lista Negra SAT Art. 69-B (EFOS) 100% offline.**

> **English summary:** `cfdi-69b-local` is a zero-dependency, zero-CDN, 100% offline Mexico CFDI 3.3/4.0 XML-to-Excel converter and SAT Art. 69-B (EFOS) blacklist auditor. It runs locally in any desktop browser (Windows, macOS, Linux) and as a Node.js CLI with zero outbound network requests during XML processing.

---

## Novedades en v0.2.1

- **Verificador Rapido de RFCs (sin XML):** Nueva tarjeta `1B. Verificador Rapido de RFCs (sin XML)` en la demo gratuita (`docs/index.html`, hasta 25 RFCs por consulta) y en Pro Offline (archivo local autonomo, RFCs ilimitados). Acepta listas separadas por coma, punto y coma, espacio o salto de linea, deduplica RFCs validos de 12 o 13 caracteres, cruza contra el indice SAT 69-B cargado (incluido CSV local propio), muestra resultados al instante y exporta CSV con BOM UTF-8. Incluye boton `Cargar 5 RFCs de prueba` (3 RFCs del listado cargado y 2 limpios).
- **CLI `--check-rfcs <archivo>`:** Verifica cualquier archivo de RFCs sin limite contra el indice integrado o un `--sat-csv` local; con `--json` imprime el resultado estructurado y con `--out <carpeta>` guarda el CSV.
- **Verificadores de outreach Batch 1 + Batch 2 (`41 READY`):** `scripts/verify_despachos_batch.js` acepta `--batch 1`, `--batch 2` o `--batch all` (default `all`, 24 + 17 = 41 READY) y `scripts/verify_despachos_sendlog.js` carga ambas tablas `D1-*` y `D2-*` por defecto para validar hashes, duplicados, traslapes con fix-pack, espaciado `>= 180 s` y tope combinado `<= 10` correos por dia UTC.

## Novedades en v0.2.0

- **Desglose contable por `TipoDeComprobante` (`I` / `E` / `P` / `N` / `T` / `OTRO`) y `Neto (I - E)`:** Separa Ingresos, Egresos / Notas de Credito, Neto `I - E`, Pagos REP, Nomina y Traslados con exactitud de centavos en `src/auditor.js`, la hoja 1 (`Resumen_Fiscal`) del `.xlsx`, el Papel de Trabajo 69-B y la interfaz web local. Los totales brutos cargados se conservan por compatibilidad claramente etiquetados.
- **100/100 GEO + SEO en localhost:** `<title>` compacto (49 caracteres), meta descripcion (150 caracteres), favicon SVG en linea (cero errores 404 de `/favicon.ico`), tarjeta Open Graph determinista `1200x630` (`docs/og-card.png`), `docs/llms.txt` conforme al estandar y `docs/llms-full.txt`.
- **Kit operativo de ventas y verificador unificado de envios:** `scripts/verify_despachos_sendlog.js` que garantiza el tope compartido de **10 correos por dia UTC** combinando `fix-pack/raw/send_log.jsonl` y `cfdi-69b-local/raw/send_log.jsonl`.

---

## Por que existe esta herramienta

- **Privacidad total (cero cargas a la nube):** Tus XMLs de clientes y proveedores nunca salen de tu computadora. No usa CDNs, analiticas ni APIs externas; puedes desconectar el Wi-Fi antes de auditar.
- **Multiplataforma sin instalar macros ni `.exe`:** Corre como un solo archivo `.html` local en Windows, macOS y Linux, o desde consola con Node.js (`>= 20`).
- **Libro Excel `.xlsx` de 5 hojas listo para cierre mensual:**
  1. `Resumen_Fiscal`: Metadatos SAT 69-B, volumen del lote, tabla `Desglose por TipoDeComprobante (I / E / P / N / T) y Neto (I - E)` con exactitud de centavos, totales brutos cargados y montos exactos en riesgo activo 69-B.
  2. `CFDIs_Detalle`: 1 fila por CFDI con datos fiscales completos, estatus 69-B de Emisor y Receptor, fecha DOF y oficio.
  3. `Conceptos`: Partidas de cada factura ligadas por UUID y RFC Emisor (con impuestos nivel concepto separados de impuestos nivel comprobante).
  4. `Pagos_REP`: Complementos de Pagos (`pago20:Pagos` / `pago10:Pagos`) con `DoctoRelacionado` (`IdDocumento`, parcialidad, saldos).
  5. `Alertas_69B_EFOS`: Solo coincidencias 69-B con nivel de riesgo (`Critico` Definitivo, `Alto` Presunto, `Informativo` Desvirtuado / Sentencia Favorable / Receptor), Subtotal e IVA en riesgo MXN, fecha DOF y nota de cumplimiento.
- **Papel de Trabajo 69-B imprimible a PDF (`papel_de_trabajo_69b.html`):** Resumen ejecutivo con fecha local de auditoria, fecha exacta del listado SAT cargado, desglose `TipoDeComprobante` + `Neto (I - E)`, RFCs/UUIDs marcados y aviso legal.

---

## Transparencia sobre la fecha del listado SAT Art. 69-B

El indice integrado (`data/sat_69b_index.json`, **1.43 MB**) fue generado el **2026-12-28 (UTC)** desde el archivo oficial publico del SAT:

- **URL oficial:** `http://omawww.sat.gob.mx/cifras_sat/Documents/Listado_Completo_69-B.csv`
- **Encabezado HTTP `Last-Modified` del SAT:** `Thu, 22 Jan 2026 22:59:33 GMT`
- **Leyenda declarada en la fila 0 del CSV SAT:** `Informacion actualizada al 31 de diciembre de 2025`
- **Fecha maxima DOF detectada en el archivo:** `2025-12-12`
- **Registros validos:** **14,143 filas RFC validas** (**14,054 RFCs unicos** tras priorizar el estatus de mayor riesgo en 81 RFCs con multiples procedimientos: `Definitivo: 11,197`, `Sentencia Favorable: 1,635`, `Presunto: 971`, `Desvirtuado: 340`).

**Mitigacion directa de vigencia:** Tanto la aplicacion web local como el CLI permiten cargar cualquier archivo `Listado_Completo_69-B.csv` mas reciente (en UTF-8 o Windows-1252/Latin-1) para reemplazar el indice integrado al instante sin instalar actualizaciones ni suscripciones.

---

## Ediciones y Precio

- **Demo Gratuita (`docs/index.html`):** Audita hasta **25 XMLs por lote** y hasta **25 RFCs por consulta** en tu navegador (`https://tlonaiagent-maker.github.io/cfdi-69b-local/`), incluye boton de 1 clic para cargar 5 XMLs sinteticos de prueba (con RFCs reales del listado 69-B) y 5 RFCs de prueba (3 del listado y 2 limpios), descarga de Excel `.xlsx` de 5 hojas, CSV de RFCs con BOM UTF-8 y Papel de Trabajo 69-B.
- **Pro Offline (archivo HTML autonomo + CLI):** XMLs y RFCs ilimitados, archivo `.html` autonomo para Windows/macOS/Linux + CLI sin suscripciones anuales: **MXN 349 pago unico (IVA incluido)**. Escribe a `tlonai.agent@gmail.com` con asunto `PRO CFDI 69-B` para dudas o soporte.
- **Compra directa en Gumroad (pago unico con tarjeta o PayPal, descarga inmediata):** `https://tlonai.gumroad.com/l/cfdi-69b-local-pro` (MXN 349).

### Paginas publicas Cierre Anual 2026

- **Buscador Lista Negra SAT 69-B (EFOS) por RFC gratis offline:** `https://tlonaiagent-maker.github.io/cfdi-69b-local/buscador-69b.html`
- **Convertir XML CFDI 3.3 y 4.0 a Excel (.xlsx) gratis offline:** `https://tlonaiagent-maker.github.io/cfdi-69b-local/xml-cfdi-a-excel.html`

---

## Comandos Exactos

### 1. Ejecutar pruebas offline automatizadas (78 pruebas, 0 red externa)

```bash
nice -n 15 node --test wiki/pitches/team-agy/cfdi-69b-local/tests/*.test.js
```

### 2. Auditar una carpeta o `.zip` de XMLs por CLI y verificar RFCs sin limite

```bash
# Ejecutar con las 10 muestras sinteticas integradas:
node wiki/pitches/team-agy/cfdi-69b-local/bin/cfdi-69b-local.js --demo --out /tmp/cfdi-demo --json

# Auditar una carpeta local con un CSV 69-B actualizado del SAT:
node wiki/pitches/team-agy/cfdi-69b-local/bin/cfdi-69b-local.js /ruta/a/xmls --sat-csv /ruta/Listado_Completo_69-B.csv --out /tmp/mi-auditoria

# Verificador Rapido de RFCs (sin XML, sin limite):
node wiki/pitches/team-agy/cfdi-69b-local/bin/cfdi-69b-local.js --check-rfcs /ruta/rfcs.txt --json
node wiki/pitches/team-agy/cfdi-69b-local/bin/cfdi-69b-local.js --check-rfcs /ruta/rfcs.txt --sat-csv /ruta/Listado_Completo_69-B.csv --out /tmp/rfcs-out
```

### 3. Reconstruir tarjeta OG, paquetes HTML5 offline y verificar GEO+SEO

```bash
# Regenerar tarjeta Open Graph 1200x630 (Pillow):
python3 wiki/pitches/team-agy/cfdi-69b-local/scripts/generate-og-card.py

# Reconstruir la demo gratuita (docs/index.html) y archivos GEO:
node wiki/pitches/team-agy/cfdi-69b-local/scripts/build-web-bundles.js
```

### 4. Verificar lote de despachos, bitacora unificada de envios y orden Pro Offline

```bash
# Verificar hashes y calidad del lote de despachos (Batch 1 + Batch 2, 41 READY):
node wiki/pitches/team-agy/cfdi-69b-local/scripts/verify_despachos_batch.js --batch all
node wiki/pitches/team-agy/cfdi-69b-local/scripts/verify_despachos_batch.js --batch 1
node wiki/pitches/team-agy/cfdi-69b-local/scripts/verify_despachos_batch.js --batch 2

# Verificar tope combinado <= 10 correos/dia UTC (fix-pack + cfdi-69b-local):
node wiki/pitches/team-agy/cfdi-69b-local/scripts/verify_despachos_sendlog.js

# Empaquetar una orden Pro Offline verificada (--dry-run seguro):
node wiki/pitches/team-agy/cfdi-69b-local/scripts/fulfill-pro-order.js --dry-run --buyer "Despacho Prueba" --email test@example.mx
```

---

## Resumen de Verificacion (v0.2.1)

| Criterio | Resultado | Evidencia |
|---|---|---|
| Verificador Rapido de RFCs (sin XML) | **PASS** | `auditRfcList` + `rfcsToCsv` con tope 25 RFCs en demo gratuita, RFCs ilimitados en Pro, CSV con BOM UTF-8, `--check-rfcs` CLI sin limite |
| Desglose `TipoDeComprobante` + `Neto (I - E)` | **PASS** | `byTipo` (`I`/`E`/`P`/`N`/`T`/`OTRO`) y `netoIngresosMenosEgresos` verificados al centavo en `auditor.js`, `.xlsx` (Python `ElementTree`), Papel de Trabajo y HTML5 |
| Auditoria localhost `geo-seo-audit` sobre `docs/` | **PASS** | **100/100 Overall** en las 3 paginas (`index.html`, `buscador-69b.html`, `xml-cfdi-a-excel.html`): `100` GEO, `100` SEO, `0` issues, `og-card.png` `1200x630`, favicon SVG en linea |
| Hub de origen `studio-site/` + dogfood combinado | **PASS** | 7 archivos publicos exactos, 0 em-dashes, 0 terminos vetados, tarjeta `1200x630`; `geo-seo-audit` **100/100** en `/` y `/cfdi-69b-local/` bajo el mismo origen localhost |
| Pruebas automatizadas (`node --test`) | **PASS** | **78 / 78 PASS**, 0 llamadas externas, `git status` limpio tras ejecucion |
| Verificadores de outreach (`verify_despachos_batch.js` + `verify_despachos_sendlog.js`) | **PASS** | Batch 1 (24) + Batch 2 (17) = **41 READY** intactos, hashes 41/41, 0 traslapes, tope combinado `<= 10/dia UTC` validado contra `fix-pack/raw/send_log.jsonl` |
| Economia Pro MX (`fulfill-pro-order.js --dry-run`) | **PASS** | Precio publico: MXN 349.00 pago unico (IVA incluido) por correo electronico |

---

## Aviso Legal

Herramienta auxiliar informativa; valide los oficios vigentes directamente en el portal del SAT y con su contador.
