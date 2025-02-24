## Requisitos Previos

- Python 3.6 o superior
- Librerías requeridas: `openpyxl`, `requests`
- Una clave de API de Google para el [servicio de validación de direcciones](https://developers.google.com/maps/documentation/address-validation/overview)

## Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/PremiumFreightMX/PFM_AddressGeolocationTool.git
   cd PFM_AddressGeolocationTool
   ```

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

3. Crea un archivo `.env` en el directorio raíz del proyecto con la API Key:
   ```
   # .env
   API_KEY="clave"
   ```

## Estructura de Archivos

Antes de usar la aplicación, asegúrate de crear los siguientes directorios:

```
├── data
│   ├── input     # Donde colocarás los archivos Excel a procesar
│   └── output    # Donde se guardarán los archivos procesados
```

## Formato del Archivo de Entrada

El archivo Excel debe contener al menos dos columnas con los siguientes encabezados:
- `Origen`: Contiene las direcciones de origen
- `Destino`: Contiene las direcciones de destino

Por ejemplo:

| Origen                            | Destino                         | Otros campos... |
|-----------------------------------|----------------------------------|-----------------|
| Calle Ejemplo 123, Ciudad, País   | Avenida Principal 456, Ciudad   | ...             |
| Calle Secundaria 789, Ciudad      | Plaza Central 101, Ciudad       | ...             |

## Uso

1. Coloca tu archivo Excel en el directorio `data/input/`

2. Ejecuta el programa principal:
   ```bash
   python main.py
   ```

3. Cuando se solicite, ingresa el nombre del archivo de Excel (incluyendo la extensión):
   ```
   Escriba el nombre del archivo: mi_archivo.xlsx
   ```

4. El programa realizará los siguientes pasos:
   - Extraerá las direcciones de origen y destino
   - Eliminará duplicados
   - Validará las direcciones utilizando la API de Google Address Validation
   - Generará un nuevo archivo en `data/output/` con el formato `tarifas_YYYYMMDD_HHMMSS.xlsx`

## Ejemplo de Salida

El archivo de salida contendrá todas las columnas originales más las siguientes columnas adicionales para cada dirección:

Para direcciones de origen:
- `origen_direccion_original`: La dirección exactamente como aparecía en el archivo original
- `origen_direccion_limpia`: La dirección formateada según Google
- `origen_confianza`: Valor de confianza (entre 0 y 1) de la validación
- `origen_latitud`: Latitud de la ubicación
- `origen_longitud`: Longitud de la ubicación
- `origen_error`: Mensaje de error (si ocurrió alguno durante la validación)

Y columnas equivalentes para las direcciones de destino.

## Notas Importantes

- La validación de direcciones consume créditos de la API de Google Maps. Asegúrate de revisar la [documentación de precios](https://developers.google.com/maps/documentation/address-validation/usage-and-billing) para entender los costos asociados.
- Para un funcionamiento óptimo, las direcciones deben ser lo más completas posibles.