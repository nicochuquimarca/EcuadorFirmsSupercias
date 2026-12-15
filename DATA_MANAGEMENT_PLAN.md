# DATA MANAGEMENT PLAN — Supercias (Ecuador) Firm-Level Data

> **Propósito de este documento.** Es la guía maestra para migrar y mantener a
> largo plazo la data cruda de la Superintendencia de Compañías, Valores y
> Seguros de Ecuador (SCVS). Está escrito para que una persona —o **otra sesión
> de Claude Code en otra computadora**— pueda retomar la migración y el
> procesamiento sin contexto previo. Léelo completo antes de mover o limpiar
> cualquier archivo.

Última actualización: 2026-12-15.

---

## 0. Filosofía (leer primero)

El activo a preservar NO es la data limpia, es **`raw` (inmutable) + `código`
(versionado)**. Con eso, la data limpia es siempre **regenerable**. Reglas:

1. **`raw/` es inmutable.** Nunca se edita a mano. Idealmente solo-lectura.
2. **El código vive en git/GitHub.** Es texto, liviano, versionado. Es lo que
   te convierte en mantenedor a largo plazo.
3. **`clean/` es regenerable**, no sagrada: sale de correr el código sobre `raw/`.
4. **Los extractos por proyecto son snapshots congelados**, con fecha y hash del
   `clean/` que usaron. Así cada paper es reproducible aunque el panel crezca.
5. **Nunca metas archivos pesados (.txt de 200 MB, .zip, .dta) a git.** Solo código.

---

## 1. Arquitectura objetivo (destino: Dropbox personal)

```
EcuadorFirmsData/                      <- repositorio de datos personal, long-term
├── raw/                               <- INMUTABLE
│   └── supercias/
│       ├── DATA_MANAGEMENT_PLAN.md    <- este archivo
│       ├── directorio/
│       │   ├── directorio_companias.xlsx
│       │   └── directorio_companias_metadata.txt
│       ├── 2000/ ... 2025/            <- un folder por año: zip + txt + metadata
│       └── ...
├── code/                              <- EN GIT (GitHub)
│   ├── 01_import/                     <- lee raw, resuelve encoding, parsea
│   ├── 02_harmonize/                  <- puente plan NIIF (630) <-> tributario (933)
│   ├── 03_build_panel/
│   └── dictionaries/                  <- catálogos consolidados (codigo->nombre->nivel->plan)
├── clean/                             <- REGENERABLE
│   └── supercias_panel.dta
├── extracts/                          <- congelados por proyecto
│   └── salario_minimo_2021_2023/
└── docs/
    └── (notas, decisiones de armonización, provenance)
```

**Separación de nubes:** `code/` -> GitHub. `raw/` + `clean/` -> Dropbox.
Evita duplicar la misma data en OneDrive **y** Dropbox a la vez.

---

## 2. Estado actual de la data (lo ya descargado)

Origen temporal de este snapshot: `OneDrive - Inter-American Development Bank
Group/Documents/Ecuador_SalarioMinimo/data/raw/supercias/`.

### 2.1 Directorio de Compañías (snapshot transversal, NO por año)
- Archivo: `directorio_companias.xlsx` — 35.94 MB (37,684,570 bytes)
- SHA256: `9466F7BBE86CD1A19EF36485729374EC39FAA4A1B5E29ABDEBC3BAA06ABBB58B`
- Descargado: 2026-12-15
- Filas: 231,434 compañías (excluye las canceladas; es el universo vigente)
- 25 columnas, incluye: RUC, NOMBRE, SITUACION LEGAL, TIPO DE COMPAÑIA,
  **CANTON / PROVINCIA / CIUDAD** (geografía), CAPITAL SUSCRITO, **CIIU Nivel 1 y 6**,
  ULTIMO AÑO BALANCE.
- Ver `directorio_companias_metadata.txt` para el detalle completo.

### 2.2 Estados Financieros por Ramo (panel, un ZIP por año)
Años ya descargados: **2021, 2022, 2023**. Disponibles en el portal: **2000–2025**.

| Año | ZIP (MB) | Archivo balances (layout) | Firmas |
|-----|----------|---------------------------|--------|
| 2021 | 27.13 | `balances_2021_1` (630 col, NIIF)      | 17,516 |
|      |       | `balances_2021_2` (876 col, anómalo)   | 1 |
|      |       | `balances_2021_3` (933 col, tributario)| 92,118 |
| 2022 | 26.45 | `balances_2022_1` (630 col, NIIF)      | 123,836 |
|      |       | `balances_2022_2` (876 col, anómalo)   | 1 |
|      |       | `balances_2022_3` (933 col, tributario)| 50 |
| 2023 | 29.59 | `balances_2023_1` (630 col, NIIF)      | 137,891 |
|      |       | `balances_2023_2` (933 col, tributario)| 1 |

Cada año trae además sus `catalogo_YYYY_N.txt` (diccionarios, ver §4).

---

## 3. GOTCHAS CRÍTICOS (no los ignores al limpiar)

1. **El número de archivo (`_1/_2/_3`) NO es estable entre años.**
   Identifica el layout por el **número de columnas**, no por el sufijo:
   - **630 columnas = plan NIIF** (cuentas empiezan en `CUENTA_1`, p.ej. `5020101`).
   - **933 columnas = plan tributario** (Formulario 101 SRI; cuentas tipo `7040`).
   - **876 columnas = anómalo** (1 sola firma en 2021 y 2022; tratar aparte o descartar).

2. **El universo migró de plan entre años.** En 2021 la mayoría de firmas (92k)
   reportó en el plan **tributario (933)**; en 2022–2023 casi todo está en el
   plan **NIIF (630)**. **No te quedes solo con "el archivo grande"**: perderías
   ~92k firmas de 2021. Para un panel comparable hay que **unir ambos planes** y
   **armonizar las cuentas de sueldos** entre ellos (ver §5).

3. **Apilar SÍ es seguro dentro de un mismo plan.** Todos los archivos de 630
   columnas comparten columnas -> apilables directamente entre años. Igual los de
   933. El puente NIIF<->tributario es el paso delicado.

4. **Codificación Latin-1 / Windows-1252.** Los `.txt` NO son UTF-8 (verás `DEM�S`
   = "DEMÁS"). Al importar en Stata usa el `encoding` adecuado
   (`import delimited ..., encoding("latin1")` o equivalente).

5. **Delimitador = TAB.** Formato ancho: 7 columnas identificadoras + cientos de
   `CUENTA_<codigo>`. Puede haber un TAB final que genera una columna vacía.

6. **NO hay número de empleados (headcount).** Estos son estados financieros:
   dan **gasto en sueldos en USD**, no cuántos trabajadores. Para empleo (conteo)
   la fuente estándar en Ecuador es el **IESS** (afiliados), no Supercias.

7. **NO hay geografía (cantón) en los balances.** Columnas id: `AÑO, EXPEDIENTE,
   RUC, NOMBRE, RAMA_ACTIVIDAD, DESCRIPCION_RAMA, CIIU`. Para cantón/provincia hay
   que **cruzar por `RUC` con el Directorio** (§2.1). Nota: el cantón del
   Directorio es el ACTUAL, no histórico.

8. **Catálogo jerárquico -> no doble-contar.** El largo del código = nivel del
   árbol (1=ACTIVO, 101=ACTIVO CORRIENTE, 10101=..., 1010101=...). Una cuenta
   padre = suma de sus hijas. Elige el nivel que necesitas; no sumes todas las
   columnas.

---

## 4. El diccionario de cuentas

- **Los archivos `catalogo_YYYY_N.txt` SON el diccionario**: cada línea es
  `codigo <TAB> nombre_de_cuenta`.
- Emparejamiento: `balances_YYYY_N.txt` <-> `catalogo_YYYY_N.txt` (mismo año,
  mismo sufijo). Cobertura verificada ~100% de las columnas de cuentas.
- Las 7 columnas identificadoras NO están en el catálogo (no son cuentas).
- Ejemplo: `CUENTA_5020101` -> "SUELDOS, SALARIOS Y DEMÁS REMUNERACIONES".

---

## 5. Cuentas clave para salario mínimo / nómina (wage bill)

**Plan NIIF (630 col):**
- `5020101` / `5020201` — Sueldos, salarios y demás remuneraciones (núcleo del wage bill)
- `5020102` / `5020202` — Aportes a la seguridad social (incl. fondo de reserva)
- `5020103` / `5020203` — Beneficios sociales e indemnizaciones
- `5010201` — Sueldos y beneficios (mano de obra directa/indirecta)

**Plan tributario (933 col):**
- `7040` / `7041` — Costo/Gasto sueldos y remuneraciones (MATERIA GRAVADA DEL IESS)
  <- especialmente útil: masa salarial formal sujeta a seguridad social.
- `7046` / `7047` — Aporte a la seguridad social

**Pendiente de decisión (documentar en `docs/`):** la equivalencia exacta
NIIF `5020101(+5020201)` <-> tributario `7040(+7041)`. No son idénticas por
definición; hay que fijar y justificar el mapeo antes de apilar planes.

---

## 6. Pasos de migración (para la nueva computadora / el otro Claude)

1. **Crear el árbol** de §1 en el Dropbox personal (`EcuadorFirmsData/`).
2. **Copiar** (no mover aún) `raw/supercias/` desde el OneDrive del IDB al Dropbox.
   Mantener los ZIP originales por año + los `.txt` extraídos + los `metadata.txt`.
3. **Verificar integridad por hash.** Recalcular SHA256 del `directorio_companias.xlsx`
   y comparar con §2.1. Para los ZIP, registrar su hash si aún no está.
4. **Marcar `raw/` como solo-lectura** (a nivel de SO o por disciplina).
5. **Inicializar `code/` como repo git** y conectarlo a GitHub (privado).
6. **Descargar los años faltantes** (2000–2020, 2024, 2025) del portal; aplicar
   el mismo procedimiento por año (ver §7). Un folder por año.
7. **Construir el diccionario consolidado** en `code/dictionaries/`.
8. **Escribir la ingesta reproducible** (§0 regla 1–3).

---

## 7. Procedimiento estándar por año nuevo

1. En el portal (ver §8), seleccionar el Año Balance y resolver el **CAPTCHA**
   (un humano debe hacerlo; Claude no resuelve CAPTCHAs). Descargar el ZIP.
2. Crear `raw/supercias/<AÑO>/` y dejar el ZIP ahí.
3. Extraer los `.txt` en esa misma carpeta (conservar el ZIP).
4. Registrar metadata: fuente, URL, fecha, **SHA256 del ZIP**, nº de columnas y
   nº de filas de cada `balances_*`, y a qué plan corresponde (630/876/933).
5. NO asumir el sufijo de archivo; detectar el layout por nº de columnas.

---

## 8. Fuentes y URLs

- Portal: SCVS > Portal de Información > Sector Societario > Información Estadística
- **Directorio de Compañías** (descarga directa, sin CAPTCHA):
  `https://mercadodevalores.supercias.gob.ec/reportes/directorioCompanias.jsf`
  Excel: `https://mercadodevalores.supercias.gob.ec/reportes/excel/directorio_companias.xlsx`
  (se actualiza a diario; cada descarga puede diferir -> por eso se guarda el hash)
- **Estados Financieros por Ramo** (con CAPTCHA, un año por descarga, 2000–2025):
  `https://appscvsgen.supercias.gob.ec/consultaCompanias/societario/estadosFinancierosPorRamo.jsf`
- Catálogo de cuentas oficial: Catálogo Único de Cuentas de la SCVS (plan NIIF) y
  Formulario 101 del SRI (plan tributario).

---

## 9. Gobernanza / propiedad (IMPORTANTE, confirmar)

- **La data cruda es PÚBLICA** (open data del gobierno ecuatoriano): guardarla en
  un Dropbox personal no plantea problema de propiedad.
- **El código de limpieza y los datasets derivados producidos en tiempo IDB**
  podrían considerarse producto de trabajo del IDB. Antes de asumir propiedad o
  mantenimiento personal a largo plazo, **confirmar con el supervisor y/o la
  política de datos del IDB** qué se puede llevar y bajo qué términos. Aclararlo
  temprano, no al momento de salir.

---

## 10. Checklist de provenance (por cada archivo en `raw/`)
- [ ] Fuente y URL exacta
- [ ] Fecha de descarga
- [ ] SHA256
- [ ] Nº de filas / columnas y plan de cuentas (para balances)
- [ ] Nota de cualquier anomalía (p.ej. sufijo de archivo vs layout)
