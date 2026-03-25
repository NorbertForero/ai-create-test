# Instrucciones para Generación de Casos de Prueba - Pipeline Chubb

## Contexto del Proyecto
Este workspace contiene historias de usuario y casos de prueba para el sistema **Pipeline 3.0** de Chubb, un sistema de emisión de pólizas de seguros para Latinoamérica.

## Estructura y Ubicación de Archivos de Pruebas

### Ubicación de Archivos
- **CSVs/**: Aquí se generan los archivos CSV con los casos de prueba para cada historia de usuario. Cada subcarpeta corresponde a una HU y contiene el archivo `PIPELINE_TEST_SUIT_BBTLM_XXXX.csv`.
- **EXCELs/**: Aquí se guardan los archivos de edición, mappings, catálogos y documentación relacionada para la edición y referencia de los casos de prueba.
- **HUs/**: Aquí se almacena la consulta de las historias de usuario. Cada subcarpeta contiene un archivo `.txt` con la información de la HU obtenida desde Jira (vía consulta al MCP server de Atlassian).

### Ejemplo de Estructura de Carpetas y Archivos (BBTLM_87)

```
CSVs/
   BBTLM-87/
      PIPELINE_TEST_SUIT_BBTLM_87.csv
EXCELs/
   (archivos de edición, mappings, catálogos, etc.)
HUs/
   BBTLM-87/
      BBTLM-87.txt
```

**Descripción:**
- En `CSVs/BBTLM-87/PIPELINE_TEST_SUIT_BBTLM_87.csv` se encuentran los casos de prueba generados para la historia BBTLM_87.
- En `EXCELs/` se almacenan los archivos de edición y documentación.
- En `HUs/BBTLM-87/BBTLM-87.txt` está la consulta de la historia de usuario BBTLM_87 obtenida desde Jira.

---

## Estructura de Archivos CSV de Casos de Prueba

### Columnas del CSV
| Columna | Descripción |
|---------|-------------|
| `ID_CP` | Identificador único del caso de prueba (formato: CPXX-Descripción breve y clara del caso de prueba) |
| `Descripcion` | Descripción detallada del escenario de prueba |
| `Requeriment` | Requisito asociado (opcional) |
| `Test Suite` | Nombre del test suite (formato: PIPELINE_TEST_SUIT_BBTLM_XXXX) |
| `Step ID` | Número de paso (1, 2, 3...) |
| `Step` | Descripción del paso a ejecutar |
| `Expected Result` | Resultado esperado del paso |
| `SQUAD` | Equipo responsable (PIPELINE) |

### Reglas de Generación

1. **Países**: Cada escenario debe replicarse para los 4 países:
   - Brasil
   - Perú
   - Ecuador
   - Colombia

2. **Pasos Base Comunes**:
   - Paso 1: Ingresar a Pipeline
   - Paso 2: Seleccionar consulta, seleccionar [País] en emisión y buscar
   - Paso 3: Seleccionar una cotización de [País]
   - Paso 4: Seleccionar Emisión
   - Pasos adicionales según escenario específico
   - Paso final: Verificación en BD o Kafka

3. **Nomenclatura**:
   - Test Suite: `PIPELINE_TEST_SUIT_BBTLM_[número_historia]`
   - ID Casos: Secuencial CPXX-Descripción breve y clara del caso de prueba (ejemplo: CP01-Validar datos de dirección para asegurador)
## Convención Visual para ID_CP

La columna ID_CP debe seguir el formato:

   CPXX-Descripción breve y clara del caso de prueba

Ejemplo:
   CP01-Validar datos de dirección para asegurador
   CP02-Validar log Kafka para beneficiario

Esto permite identificar rápidamente el caso y su propósito, siguiendo el estándar visual solicitado.

4. **Escenarios a Cubrir**:
   - Flujo exitoso (happy path)
   - Flujos alternativos
   - Flujos de error
   - Validaciones en base de datos
   - Validaciones de eventos en Kafka
   - Errores y asignación a workbasket de emisión manual

## Archivos de Historia (HUs)

Los archivos `.txt` en la carpeta **HUs/** contienen la consulta de la historia de usuario desde Jira, obtenida mediante el MCP server de Atlassian. Incluyen:
- URL de la historia
- Criterios de aceptación
- Referencias a mappings y documentación
- Enlaces a historias relacionadas

## Mappings y Documentación Relacionada

- Campos Mandatorios, Opcionales y Automaticos y errores handling Pipeline 3.0 V2.0.xlsx
- Mapping de Reserva - Ws Booking Policy mapping.xlsx
- Catálogos de validación por país

## Flujos Comunes del Sistema

### Emisión de Pólizas
1. Validación de datos del middleware (request canónico)
2. Comparación con datos precargados (UW/Hubb)
3. Reemplazo según criterios de aceptación
4. Validación de campos mandatorios y condicionados
5. Obtención de campos calculados de catálogo
6. Guardado en base de datos
7. Generación de eventos en Kafka

### Manejo de Errores
- Errores de validación → Evento Kafka → Workview → Workbasket emisión manual
- Errores técnicos → Reintentos según configuración de arquitectura
- Registro de logs en Kafka para trazabilidad

## Convenciones

- Los casos de prueba positivos van primero
- Los casos de error van después
- Agrupar por funcionalidad antes de por país
- Incluir verificación de eventos Kafka para flujos de error
