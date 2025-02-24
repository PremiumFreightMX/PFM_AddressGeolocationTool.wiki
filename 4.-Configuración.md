## Configuración de la API de Google Maps

Este proyecto utiliza la API de validación de direcciones de Google Maps para verificar y enriquecer las direcciones. A continuación se detallan los pasos para configurar correctamente esta integración.

### Obtener una API Key de Google Maps

1. Ve al [Panel de Google Cloud](https://console.cloud.google.com/)
2. Crea un nuevo proyecto o selecciona uno existente
3. Navega a "APIs y Servicios" > "Biblioteca"
4. Busca y activa la API "Address Validation API"
5. Navega a "APIs y Servicios" > "Credenciales"
6. Haz clic en "Crear credenciales" > "Clave de API"
7. Copia la clave generada

### Restricciones recomendadas para la API Key

Por seguridad, es recomendable restringir tu API Key:

1. En la sección de credenciales, haz clic en la clave creada
2. En "Restricción de aplicación", selecciona "Servidores HTTP"
3. Añade las direcciones IP desde donde ejecutarás la aplicación
4. En "Restricción de API", selecciona "Address Validation API"
5. Guarda los cambios

### Configurar la API Key en el proyecto

1. Crea un archivo `.env` en el directorio raíz del proyecto
2. Añade tu API Key al archivo:

```
API_KEY=tu_clave_de_api_de_google
```

3. Asegúrate de que el archivo `.env` esté incluido en `.gitignore` para no compartir accidentalmente tu clave

## Formato de Archivos

### Archivo de Entrada

El sistema espera un archivo Excel (`.xlsx`) con la siguiente estructura:

- Debe tener una fila de encabezado (primera fila)
- Debe contener al menos dos columnas con los encabezados exactos:
  - `Origen`: Para las direcciones de origen
  - `Destino`: Para las direcciones de destino
- Puede contener otras columnas adicionales (se mantendrán en el archivo de salida)

Ejemplo de estructura mínima:

| Origen | Destino |
|--------|---------|
| Calle 1 | Calle A |
| Calle 2 | Calle B |

### Archivo de Salida

El sistema generará un archivo Excel con:

- Todas las columnas originales
- Nuevas columnas para los datos de validación:

Para las direcciones de origen:
- `origen_direccion_original`: La dirección tal como apareció en el archivo original
- `origen_direccion_limpia`: La dirección formateada por Google Maps
- `origen_confianza`: Valor de confianza (0.0-1.0) basado en la calidad de la validación
- `origen_latitud`: Coordenada de latitud
- `origen_longitud`: Coordenada de longitud
- `origen_error`: Mensaje de error (si ocurrió alguno)

Para las direcciones de destino:
- Columnas equivalentes con el prefijo `destino_` en lugar de `origen_`

## Ubicación de Archivos

- Los archivos de entrada deben colocarse en: `./data/input/`
- Los archivos de salida se generarán en: `./data/output/`

## Consideraciones sobre Cuotas y Costos

La API de validación de direcciones de Google Maps es un servicio de pago. Debes tener en cuenta:

- Cada validación de dirección única cuenta como una solicitud
- Google Maps tiene cuotas y costos asociados
- El proyecto está diseñado para minimizar las solicitudes mediante:
  - Deduplicación de direcciones
  - Procesamiento por lotes

Consulta la [documentación oficial de precios](https://developers.google.com/maps/documentation/address-validation/usage-and-billing) para más información sobre costos y cuotas.