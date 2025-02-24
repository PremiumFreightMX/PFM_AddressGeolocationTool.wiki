## Visión General

Este proyecto está diseñado para procesar, validar y enriquecer direcciones contenidas en archivos Excel. La arquitectura sigue un diseño modular donde cada componente tiene una responsabilidad única y bien definida.

## Diagrama de Flujo

El flujo de trabajo de la aplicación se puede resumir en el siguiente diagrama:

```
Input Excel File → Extracción de Direcciones → Deduplicación → Validación → Escritura del Resultado
```

## Estructura del Proyecto

```
├── main.py                      # Punto de entrada principal
├── .env                         # Archivo de configuración (API Key)
├── data/
│   ├── input/                   # Archivos Excel de entrada
│   └── output/                  # Archivos Excel procesados
└── modules/
    ├── address_extractor.py     # Extrae direcciones del archivo Excel
    ├── address_deduplicator.py  # Elimina direcciones duplicadas
    ├── address_validator.py     # Valida direcciones usando Google Maps API
    └── data_writer.py           # Escribe resultados en un nuevo archivo Excel
```

## Módulos Principales

### 1. AddressExtractor

**Propósito**: Extraer todas las direcciones (origen y destino) de un archivo Excel.

**Funcionalidad clave**:
- Carga un archivo Excel desde el directorio `data/input/`
- Identifica las columnas "Origen" y "Destino"
- Extrae todas las direcciones no vacías de estas columnas

### 2. AddressDeduplicator

**Propósito**: Eliminar direcciones duplicadas para reducir llamadas a la API.

**Funcionalidad clave**:
- Convierte la lista de direcciones en un conjunto (set) para eliminar duplicados
- Devuelve una lista de direcciones únicas

### 3. AddressValidator

**Propósito**: Validar direcciones usando la API de Google Maps y calcular su nivel de confianza.

**Funcionalidad clave**:
- Realiza llamadas a la API de Google Maps para cada dirección
- Calcula un nivel de confianza basado en varios factores:
  - Granularidad de la validación
  - Si la dirección está completa
  - Si tiene componentes no confirmados, inferidos o reemplazados
- Obtiene las coordenadas geográficas (latitud/longitud)
- Maneja errores de la API

**Algoritmo de confianza**:
El método `_calculate_confidence` asigna un valor base según la granularidad de la validación y luego ajusta este valor basado en otros factores:
- Mayor confianza si la dirección está completa (+0.05)
- Menor confianza si tiene componentes no confirmados (-0.10)
- Menor confianza si tiene componentes inferidos (-0.05)
- Menor confianza si tiene componentes reemplazados (-0.05)

### 4. DataWriter

**Propósito**: Escribir los resultados de la validación en un nuevo archivo Excel.

**Funcionalidad clave**:
- Carga el archivo Excel original
- Agrega nuevas columnas para los datos de validación
- Para cada fila, busca la información de validación correspondiente
- Escribe el resultado en un nuevo archivo con marca de tiempo en `data/output/`

## Flujo de Ejecución

1. El usuario ejecuta `main.py`
2. Se solicita el nombre del archivo a procesar
3. `AddressExtractor` extrae todas las direcciones
4. `AddressDeduplicator` elimina direcciones duplicadas
5. `AddressValidator` valida cada dirección única
6. `DataWriter` escribe los resultados en un nuevo archivo

## Consideraciones Técnicas

### API de Google Maps

El proyecto utiliza la API de validación de direcciones de Google Maps, que proporciona:
- Direcciones correctamente formateadas
- Coordenadas geográficas
- Información sobre la precisión de la validación

### Manejo de Excel

Se utiliza la biblioteca `openpyxl` para:
- Leer archivos Excel de entrada
- Mantener la estructura original del archivo
- Agregar nuevas columnas con los datos de validación
- Crear archivos Excel de salida