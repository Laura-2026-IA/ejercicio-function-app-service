# Diagramas de flujo — EjercicioAzFunction

La aplicación presenta una sola pantalla; no implementa navegación entre rutas. El usuario carga un archivo `.txt`, revisa el resultado en el historial y puede iniciar otro análisis desde la misma vista.

## 1. Navegación de la interfaz

```mermaid
flowchart TD
    A([Abrir aplicación]) --> B[Pantalla LOG ANALYZER]
    B --> C[Ver historial y estado]
    C --> D{¿Iniciar escaneo?}
    D -- No --> C
    D -- Sí --> E[Seleccionar archivo .txt]
    E --> F{¿Archivo con tipo text/plain?}
    F -- No --> G[Mostrar error de formato y limpiar selección]
    G --> C
    F -- Sí --> H[Leer archivo y agregar evento al historial]
    H --> I{¿Parece un log y no contiene patrones bloqueados?}
    I -- No --> J[Mostrar bloqueo de seguridad]
    J --> C
    I -- Sí --> K[Enviar solicitud a Azure Function]
    K --> L{¿Respuesta HTTP exitosa?}
    L -- No --> M[Mostrar error de enlace]
    M --> C
    L -- Sí --> N[Mostrar resultado en el historial]
    N --> C
```

## 2. Estructura del software

```mermaid
flowchart LR
    U[Usuario] --> UI

    subgraph FE[Frontend — React y Vite]
        UI[App.jsx<br/>Pantalla única]
        STATE[Estado local<br/>historial, error y carga]
        CHECK[Validación y lectura<br/>del archivo]
        ENV[Configuración Vite<br/>VITE_API_URL y VITE_API_KEY]
        UI <--> STATE
        UI --> CHECK
        CHECK --> ENV
    end

    ENV -->|POST text/plain| FN

    subgraph AZ[Azure]
        FN[Azure Function HTTP<br/>analizadorHttp]
        FOUNDRY[Azure AI Foundry<br/>AgenteAnalizadorReportes]
        BLOB[Azure Blob Storage<br/>reportes-procesados]
        FN -->|Analizar el log| FOUNDRY
        FN -.->|Respaldo asíncrono del original y JSON| BLOB
    end

    FOUNDRY -->|Resultado JSON| FN
    FN -->|200 con JSON| UI
```

## 3. Proceso de análisis

```mermaid
flowchart TD
    A([Inicio]) --> B[Seleccionar archivo]
    B --> C{¿Archivo seleccionado?}
    C -- No --> Z([Fin])
    C -- Sí --> D{¿MIME text/plain?}
    D -- No --> E[Mostrar error de formato]
    E --> Z
    D -- Sí --> F[Leer contenido como texto]
    F --> G[Agregar nombre y tamaño al historial]
    G --> H{¿Contiene patrones bloqueados?}
    H -- Sí --> I[Rechazar antes del fetch]
    I --> Z
    H -- No --> J{¿Coincide con patrón de log?}
    J -- No --> I
    J -- Sí --> K[POST al endpoint configurado<br/>Content-Type: text/plain]
    K --> L{¿Contenido no vacío?}
    L -- No --> M[Function responde 400]
    M --> R[Frontend muestra error de enlace]
    L -- Sí --> N[Crear conversación con agente Foundry]
    N --> O[Solicitar análisis y extraer JSON]
    O --> P{¿Análisis y JSON válidos?}
    P -- No --> Q[Function registra error y responde 500]
    Q --> R
    P -- Sí --> S[Guardar original y resultado<br/>en Blob Storage en segundo plano]
    S --> T[Function responde 200 con JSON]
    T --> U[Frontend agrega resultado al historial]
    U --> V[Mostrar urgencia, categoría,<br/>resumen y pasos de solución]
    V --> Z
    R --> Z
```

## Componentes y referencias

- La pantalla, validación del archivo, solicitud HTTP y presentación del resultado están en [App.jsx](../frontend/src/App.jsx).
- El punto de entrada React está en [main.jsx](../frontend/src/main.jsx).
- El endpoint `POST /api/analizadorHttp`, la llamada a Foundry y el respaldo en Blob Storage están en [analizadorHttp.js](../src/functions/analizadorHttp.js).
- `VITE_API_URL` y `VITE_API_KEY` son nombres de configuración del frontend; sus valores no se incluyen en este documento.
