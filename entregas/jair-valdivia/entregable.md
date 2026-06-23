# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** jair-valdivia
- **Fecha de entrega:** 23 de junio de 2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): API REST ASP.NET Core C# (AntaresAPI), proyecto de trabajo real, varios meses de recorrido, con convenciones propietarias acumuladas.

---

## 1. Hallazgos de la auditoría (Parte A)

> 5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.

### 1. Nomenclatura de objetos: tabla base sin esquema + sufijo de acción o dato

Los controladores y clases de modelo se nombran a partir de la **tabla base sin incluir el esquema**.
Cuando un objeto extiende o complementa esa tabla base, se le agrega un sufijo que describe
la acción o el dato que manipula.

**Ejemplo:** `OrdenVentaDetalleTmpPrecio`
- `OrdenVentaDetalle` → tabla base
- `Tmp` → indica que es una estructura temporal
- `Precio` → indica el dato específico que se actualiza

Esto no se infiere del análisis de carpetas ni de los namespaces documentados.

---

### 2. Orden de filtros en el SQL dinámico: el filtro principal va primero

Cuando se construye el `WHERE` dinámico a partir del header `Parameters`, existe una convención
de orden: **el filtro principal se declara primero**, y los filtros secundarios o derivados van
debajo de él.

**Ejemplo:** Si el filtro principal es `Fecha`, entonces `FechaInicio` y `FechaFin` se agregan
en las líneas siguientes, subordinados al filtro de fecha.

El análisis documenta el mecanismo del `Parameters` header pero no describe el criterio de
ordenamiento al componer el `WHERE`.

---

### 3. Integración JDE: clase separada para request y para response

Los endpoints del módulo `JDE/` siguen un patrón distinto al resto de la API.
Mientras que los endpoints estándar usan clases de infraestructura compartidas para
ejecutar queries contra SQL Server, los endpoints de integración con JD Edwards
definen una **clase específica para el request** (parámetros de entrada al proceso JDE)
y otra **clase específica para el response** (estructura de datos que devuelve JDE).

Esto se debe a que la integración con JD Edwards usa Oracle como base de datos
y una librería de conexión distinta, lo que requiere un contrato de entrada/salida
propio por cada módulo de integración, en lugar de reutilizar la infraestructura
SQL Server del resto de la API.

---

### 4. Todo endpoint que invoca un stored procedure es POST, aunque solo consulte

Cuando un endpoint ejecuta un stored procedure — incluso si su única función es recuperar datos —
se implementa como **HTTP POST**, no como GET.

**Motivo práctico:** los SPs pueden requerir múltiples parámetros de entrada complejos,
pueden usar tablas temporales internas o parámetros de salida (`OUTPUT`), lo cual no se
adapta bien al modelo de filtros dinámicos via header `Parameters` que usa el GET.

El análisis documenta que GET usa `Parameters` para SQL dinámico y POST para UPSERT,
pero no menciona esta regla para el caso de SPs de solo lectura.

---

### 5. Clase con arreglo de otra clase: ambas se definen en el mismo archivo

Cuando una clase de modelo contiene una propiedad que es un **arreglo de otra clase**,
ambas clases se declaran en el **mismo archivo `.cs`**, no en archivos separados.

**Ejemplo:** si `clOrdenVenta` tiene una propiedad `List<clOrdenVentaDetalle>`,
la definición de `clOrdenVentaDetalle` vive en el mismo archivo que `clOrdenVenta`.

Esta convención no está documentada en el análisis ni es deducible de la estructura de carpetas.
Reduce la fragmentación de archivos y mantiene juntos los tipos que conceptualmente van ligados.

---

## 2. SKILL.md de la skill creada (Parte B)

```markdown
---
name: antares-api-crear-endpoint
description: Crea un nuevo endpoint en AntaresAPI (ASP.NET Core C#). Activar cuando el usuario
  pida crear controlador, nuevo endpoint, agregar API, nuevo GET/POST/DELETE o clase DTO en
  AntaresAPI. No activar para otros proyectos ni para modificar endpoints existentes.
allowed-tools: Bash(rg *)
---

# AntaresAPI — Crear Endpoint

Sigue estos pasos en orden. No crees ningún archivo hasta completar todas las validaciones
previas. Si alguna validación falla, reporta el problema específico y espera confirmación
del usuario antes de continuar.

---

## Paso 1 — Recopilar información

Confirmar con el usuario antes de continuar:

- **Módulo**: nombre exacto (ver lista al final)
- **Feature / Entidad**: nombre de la entidad (ej. `Almacen`, `OrdenVenta`)
- **Tipo de endpoint**: GET, POST upsert, DELETE, o POST con Stored Procedure
- **Nombre de vista o tabla en BD**: (ej. `vsAlmacen`, `LDMAlmacen`)

---

## Paso 2 — Validaciones previas (obligatorias)

Ejecutar todas antes de crear cualquier archivo. Si alguna falla, reportar el error
específico y detener hasta recibir confirmación del usuario.

### 2a. Verificar módulo

Confirmar que la carpeta exista en `Controllers/` y en `Clases/`. El nombre debe
coincidir exactamente con los módulos disponibles listados al final.

### 2b. Verificar duplicados

```bash
rg "class {Feature}Controller" --type cs
rg "class cl{Feature}" --type cs
```

Si existe algún resultado, reportar la ubicación exacta. Dos controladores con el
mismo nombre causan conflicto de rutas en tiempo de ejecución aunque estén en
módulos distintos.

### 2c. Verificar vista o tabla en BD

Proporcionar al usuario la query correspondiente y esperar confirmación de que
el objeto existe antes de continuar.

**GET — verificar vista:**
```sql
SELECT * FROM INFORMATION_SCHEMA.VIEWS
WHERE TABLE_SCHEMA = 'dbo' AND TABLE_NAME = 'vs{Feature}'
```

**POST/DELETE — verificar tabla:**
```sql
SELECT * FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'dbo' AND TABLE_NAME = '{NombreTabla}'
```

---

## Paso 3 — Crear clase DTO

**Ruta:** `Clases/{Modulo}/{Feature}/cl{Feature}.cs`

### Reglas

- Solo propiedades con valor por defecto — sin constructores ni métodos
- `WDId` siempre es la primera propiedad
- Fechas: `string = string.Empty` — **nunca** `DateTime`
- `string` → `= string.Empty` | `int` / `decimal` → `= 0` | `bool` → `= false`

### Campos excluidos — nunca incluir en la clase DTO

`FchReg`, `FchAct`, `IpReg`, `IpAct`, `MqnReg`, `MqnAct`, `UsrReg`, `UsrAct`,
`ProgName`, `UsrSQLReg`, `UsrSqlAct`

Estos campos se escriben directamente en el SQL del controlador.

### Ejemplo simple

```csharp
namespace AntaresAPI.Clases.Almacen.Almacen
{
    public class clAlmacen
    {
        public int WDId { get; set; } = 0;
        public string NmAlmacen { get; set; } = string.Empty;
        public string FechaInicio { get; set; } = string.Empty;
        public decimal Importe { get; set; } = 0;
        public bool Vigente { get; set; } = false;
    }
}
```

### Maestro-detalle — ambas clases en el mismo archivo

```csharp
namespace AntaresAPI.Clases.Planeacion.PedidoProgramaCrear
{
    public class clPedidoProgramaCrear
    {
        public string FechaPedido { get; set; } = string.Empty;
        public List<clPedidoProgramaCrearArticulos> Articulos { get; set; }
    }

    public class clPedidoProgramaCrearArticulos
    {
        public int Linea { get; set; } = 0;
        public string CodArticulo { get; set; } = string.Empty;
    }
}
```

---

## Paso 4 — Crear controlador

**Ruta:** `Controllers/{Modulo}/{Feature}/{Feature}Controller.cs`

### Flujo estándar — todos los métodos siguen estos 4 pasos

```
1. Leer headers   →  clHTTPHeader.GetHeaderValues(Request)
2. Instanciar     →  new clApiRequest() + asignar metadatos
3. Construir SQL  →  cApiRequest.SqlCode = $@"..."
4. Retornar       →  Content(JsonConvert.SerializeObject(cApiRequest.executeRequest()), "application/json")
```

Metadatos del paso 2:
```csharp
cApiRequest.databaseName = "Antares";
cApiRequest.apiName      = "{Feature}Controller/Metodo";
cApiRequest.userID       = headers.userID;
cApiRequest.ip           = headers.ip;
cApiRequest.mqn          = headers.mqn;
cApiRequest.usr          = headers.usr;
cApiRequest.token        = headers.token;
```

### Comentario XML para Swagger

Usar **tabulaciones** (no espacios) para indentar el JSON en `<remarks>`:

```csharp
/// <summary>
/// OBTIENE {Feature}
/// </summary>
/// <remarks>
/// Parameters
///
///
/// 	{
/// 		"Campo1":"tipo",
/// 		"Campo2":"tipo",
/// 	}
///
/// </remarks>
```

---

### Patrón GET

- Consulta siempre una **vista** (`vs{Nombre}`), nunca la tabla directa
- `WHERE 1=1` con filtros condicionales
- Incluir todos los campos de la vista como filtros opcionales, en el mismo orden que la vista
- Filtros de rango van **inmediatamente debajo** del filtro principal de su columna

```csharp
[HttpGet]
public ContentResult Get([FromBody] cl{Feature} jParameters)
{
    var headers = clHTTPHeader.GetHeaderValues(Request);
    var cApiRequest = new clApiRequest();
    cApiRequest.databaseName = "Antares";
    cApiRequest.apiName      = "{Feature}Controller/Get";
    cApiRequest.userID       = headers.userID;
    cApiRequest.ip           = headers.ip;
    cApiRequest.mqn          = headers.mqn;
    cApiRequest.usr          = headers.usr;
    cApiRequest.token        = headers.token;

    string sColumnNames = "*";
    if (jParameters.ColumnNames != null) sColumnNames = jParameters.ColumnNames;

    cApiRequest.SqlCode = $@"SELECT {sColumnNames} FROM dbo.vs{Feature} WHERE 1=1";

    if (jParameters.WDId != 0) {
        cApiRequest.SqlCode += " AND WDId = " + jParameters.WDId;
        cApiRequest.totalParameters++;
    }
    if (jParameters.NmCampo != null) {
        cApiRequest.SqlCode += " AND NmCampo = '" + jParameters.NmCampo + "'";
        cApiRequest.totalParameters++;
    }
    if (jParameters.Importe != 0) {
        cApiRequest.SqlCode += " AND Importe = " + jParameters.Importe;
        cApiRequest.totalParameters++;
    }
    if (jParameters.ImporteDesde != 0) {
        cApiRequest.SqlCode += " AND Importe >= " + jParameters.ImporteDesde;
        cApiRequest.totalParameters++;
    }
    if (jParameters.ImporteHasta != 0) {
        cApiRequest.SqlCode += " AND Importe <= " + jParameters.ImporteHasta;
        cApiRequest.totalParameters++;
    }

    return Content(JsonConvert.SerializeObject(cApiRequest.executeRequest()), "application/json");
}
```

---

### Patrón POST upsert

No existe `[HttpPut]`. El POST hace INSERT o UPDATE según si el registro existe.
Los campos de auditoría se escriben en el SQL, no en la clase.

```csharp
[HttpPost]
public ContentResult Post([FromBody] cl{Feature} cObj)
{
    var headers = clHTTPHeader.GetHeaderValues(Request);
    var cApiRequest = new clApiRequest();
    // ... metadatos ...

    cApiRequest.SqlCode = $@"
        IF EXISTS (SELECT 1 FROM dbo.{Tabla} WITH (NOLOCK) WHERE WDId = {cObj.WDId})
        BEGIN
            UPDATE dbo.{Tabla} SET
                Campo = '{cObj.Campo}',
                FchAct = GETDATE(), IpAct = '{cApiRequest.ip}', MqnAct = '{cApiRequest.mqn}',
                UsrAct = '{cApiRequest.usr}', ProgName = '{cApiRequest.apiName}'
            WHERE WDId = {cObj.WDId}
        END
        ELSE
        BEGIN
            INSERT INTO dbo.{Tabla} (Campo, FchReg, IpReg, MqnReg, UsrReg, ProgName)
            VALUES ('{cObj.Campo}', GETDATE(), '{cApiRequest.ip}', '{cApiRequest.mqn}',
                    '{cApiRequest.usr}', '{cApiRequest.apiName}')
        END
        SELECT * FROM dbo.vs{Feature} WITH (NOLOCK) WHERE WDId = SCOPE_IDENTITY()
    ";

    return Content(JsonConvert.SerializeObject(cApiRequest.executeRequest()), "application/json");
}
```

---

### Patrón DELETE

```csharp
[HttpDelete]
[Route("{WDId}")]
public ContentResult Delete(int WDId)
{
    var headers = clHTTPHeader.GetHeaderValues(Request);
    var cApiRequest = new clApiRequest();
    // ... metadatos ...

    cApiRequest.SqlCode = $"DELETE FROM dbo.{Tabla} WHERE WDId = {WDId}";

    return Content(JsonConvert.SerializeObject(cApiRequest.executeRequest()), "application/json");
}
```

---

### Patrón POST con Stored Procedure

Usar cuando la lógica es compleja. El verbo es siempre **POST** aunque el SP
solo consulte datos.

**Prefijos de SP:** `prcget` lectura | `prcpos` escritura | `prcset` actualización

**Schema por módulo:**
`alm.` Almacen | `pro.` Produccion | `rec.` RecursosHumanos | `pla.` Planeacion |
`ing.` Ingenieria | `cdp.` ControlProduccion | `itm.` Articulo | `pte.` ProductoTerminado

```csharp
// Variante 1 — objeto completo serializado como JSON
string sJson = JsonConvert.SerializeObject(cMiClase);
cApiRequest.SqlCode = $@"EXEC {schema}.prc{tipo}{Nombre} '{sJson}',
    '{cApiRequest.ip}', '{cApiRequest.mqn}', '{cApiRequest.usr}', '{cApiRequest.apiName}'";

// Variante 2 — lista serializada como JSON
string sJson = JsonConvert.SerializeObject(cMiLista);
cApiRequest.SqlCode = $@"EXEC {schema}.prc{tipo}{Nombre} '{sJson}',
    '{cApiRequest.ip}', '{cApiRequest.mqn}', '{cApiRequest.usr}', '{cApiRequest.apiName}'";

// Variante 3 — parámetros individuales sin serializar
cApiRequest.SqlCode = $@"EXEC {schema}.prc{tipo}{Nombre} {param1}, '{param2}',
    '{cApiRequest.ip}', '{cApiRequest.mqn}', '{cApiRequest.usr}', '{cApiRequest.apiName}'";
```

---

## Referencia rápida

### Convenciones de nombres

| Elemento | Patrón | Ejemplo |
|---|---|---|
| Clase DTO | `cl{Entidad}` | `clAlmacen`, `clDescuentoGrupo` |
| Vista SQL | `vs{Nombre}` | `vsAlmacen`, `vsSaldoClienteVencido` |
| Tabla SQL | sin prefijo o con tipo | `LDMAlmacen`, `INMRequisicion` |
| Ruta controlador | `[Route("{Modulo}/[controller]")]` | `Ventas/DescuentoGrupo` |
| SP lectura | `schema.prcget{Nombre}` | `alm.prcgetSaldos` |
| SP escritura | `schema.prcpos{Nombre}` | `alm.prcposMovimiento` |
| SP actualización | `schema.prcset{Nombre}` | `alm.prcsetEstatus` |

### Módulos disponibles

`Produccion`, `RecursosHumanos`, `Ingenieria`, `Almacen`, `ControlProduccion`,
`Planeacion`, `Seguridad`, `Articulo`, `Finanzas`, `Moldes`, `JDE`, `Ventas`,
`Nice`, `Ahorro`, `Calidad`, `Clientes`, `Compras`, `Configuracion`, `Dorado`,
`Laboratorio`, `ProductoTerminado`
```

---

## 3. Diario de decisiones

**Skill creada:** `antares-api-crear-endpoint` — guía paso a paso para que Claude
cree nuevos endpoints en AntaresAPI (ASP.NET Core C#) siguiendo las convenciones
propietarias del proyecto: validaciones previas, clase DTO, y patrones de
controlador (GET, POST upsert, DELETE, POST con SP).

**Decisiones de diseño tomadas:**

- **Decisión 1 — Un solo archivo `SKILL.md` en lugar de archivos de soporte separados:**
  La guía fuente cabe bien estructurada sin superar las 500 líneas recomendadas. Para el sandbox,
  un solo archivo reduce fricción al revisar y subir al PR. Si la skill crece (más patrones, más
  módulos), sería el momento de mover los ejemplos a un `examples.md` separado.

- **Decisión 2 — Avisar errores de validación y esperar confirmación, no bloquear silenciosamente:**
  La skill no crea ningún archivo hasta que todas las validaciones del Paso 2 pasen. Si alguna
  falla, reporta el problema específico y detiene el flujo. La decisión de continuar es siempre
  del usuario, no de Claude.

- **Decisión 3 — `allowed-tools: Bash(rg *)` para duplicados; queries SQL no:**
  La búsqueda de duplicados se puede ejecutar sobre el filesystem. Las validaciones SQL requieren
  conexión MCP a SQL Server que no está configurada en el sandbox, por lo tanto la skill las
  formatea listas para que el usuario las corra manualmente y confirme el resultado.

- **Decisión 4 — El `description` limita el scope a creación, no a modificación:**
  Se especificó explícitamente "No activar para otros proyectos ni para modificar endpoints
  existentes" para evitar que Claude active la skill ante preguntas como "¿cómo funciona
  el endpoint de Almacén?" que no corresponden al flujo de creación.

- **Decisión 5 — Ejemplos de código: solo los necesarios para entender cada patrón:**
  Se mantuvieron todos los patrones completos porque cada uno tiene diferencias no triviales.
  Recortarlos hubiera obligado a Claude a inferir detalles que en este proyecto tienen
  convención fija.

**Qué me resultó fácil:**
- Trasladar la estructura de la guía al cuerpo de la skill — ya estaba en formato correcto.
- Identificar qué información va en el frontmatter vs en el cuerpo.
- Definir los campos excluidos del DTO — la lista era explícita en la guía.
- Elegir el tema: era evidente que documentar la creación de APIs resuelve un problema real inmediato.

**Qué me resultó ambiguo o difícil de decidir:**
- **El `description` exacto:** El borde entre "crear un endpoint" y "preguntar sobre uno existente"
  es difuso en lenguaje natural. No tengo certeza de que la redacción actual evite falsos positivos.
- **¿Un archivo o varios?** La decisión fue pragmática para el sandbox, no técnicamente convencida.
  Con ejemplos tan extensos, separar en `examples.md` podría reducir tokens en contexto.
- **Las validaciones SQL sin MCP:** Dejar las queries SQL como instrucciones para el usuario es
  correcto para el sandbox, pero en producción sería un cuello de botella.
- **Nivel de detalle en el flujo estándar:** No era claro si Claude necesita los 4 pasos repetidos
  en cada patrón, o si bastaba con describirlos una vez y referenciarlos.

**Tiempo real invertido:**

| Actividad | Tiempo estimado |
|---|---|
| Lectura y análisis de la guía fuente | 10 min |
| Responder preguntas de diseño y tomar decisiones | 5 min |
| Revisión del `SKILL.md` generado | 5 min |
| **Total** | **~20 min** |

**Qué probaría si tuviera más tiempo:**
- Separar los ejemplos de código en un `examples.md` de soporte y medir si Claude sigue
  los patrones igual de bien cuando el código está referenciado en lugar de estar inline.
- Agregar inyección dinámica de contexto con `` !`tree Controllers/ --type d` `` para que
  Claude vea los módulos existentes en tiempo real en lugar de depender de la lista hardcodeada.

**¿Usé IA para crear la skill?**
- El contenido técnico (patrones de código, convenciones, reglas) viene de una guía interna
  del proyecto que yo redacté previamente.
- Claude Code se usó para trasladar esa guía al formato de skill, aplicar la estructura de
  frontmatter + pasos, y sugerir el nivel de detalle adecuado.
- Las decisiones de diseño (scope del `description`, validaciones, qué incluir o excluir)
  las tomé yo.

### Resultado de la prueba (Paso 8)

**¿Se activó cuando esperaba?**
No. La skill no se activó automáticamente ante el prompt de prueba. Fue necesario
invocarla manualmente con `/antares-api-crear-endpoint`.

**¿El resultado fue el que quería?**
Sí. Una vez invocada manualmente, Claude siguió el flujo correctamente: solicitó
la información del Paso 1, ejecutó las validaciones del Paso 2 antes de crear
cualquier archivo, y aplicó los patrones de código esperados.

**¿Qué falló?**
El `description` no fue suficientemente efectivo para la activación automática.
El texto actual describe bien qué hace la skill, pero no está redactado en los
términos que un desarrollador usaría naturalmente al pedir ayuda a Claude.

Frases como *"crear controlador"* o *"agregar API"* son técnicas y correctas,
pero en la práctica la solicitud fue algo más cercano a lenguaje natural donde
Claude no encontró coincidencia suficiente para activarla solo.

**Hipótesis sobre la causa:**
El `description` prioriza restringir el scope (*"No activar para..."*) sobre describir
los casos de activación con ejemplos concretos de frases reales. El campo `when_to_use`
habría sido el lugar correcto para agregar ejemplos de frases disparadoras, y no se usó.

**Qué cambiaría (sin iterar ahora):**
Agregar un bloque `when_to_use` con ejemplos literales de lo que un desarrollador escribiría:

```yaml
when_to_use: |
  Ejemplos de frases que deben activar esta skill:
  - "necesito un nuevo endpoint para..."
  - "crea el controlador de..."
  - "agrega una API que..."
  - "quiero exponer la tabla X"
  - "cómo creo el GET para..."
```
