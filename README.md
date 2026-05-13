# 🌦️ IoT Real-Time Weather Station & Environmental Monitoring System

## 👥 Resumen Ejecutivo
Diseño e implementación de una solución integral de Internet de las Cosas (IoT) para la adquisición, transmisión, persistencia y visualización de variables meteorológicas en tiempo real. El sistema arquitectura un flujo de datos continuo desde hardware embebido en el borde (*Edge Computing*) hasta una infraestructura en la nube, garantizando baja latencia en la telemetría y un panel de control dinámico para la toma de decisiones.

---

## 🏗️ Arquitectura del Sistema y Flujo de Datos

El proyecto se estructura en tres capas principales: Adquisición (Hardware), Servidor de Ingesta (Backend) y Visualización (Frontend).

```mermaid
flowchart LR
    %% Capa Edge
    subgraph Edge_Layer [Capa de Adquisición]
        A[Sensores Ambientales] -->|Señales Análogas/Digitales| B[Raspberry Pi 4]
        B -->|Python Core / HTTP POST| C[Payload JSON/Form]
    end

    %% Capa Cloud
    subgraph Cloud_Backend [Infraestructura de Servidor]
        C -->|REST API Request| D[PHP Ingestion Gateway]
        D -->|Validación e Inserción| E[(MySQL Relational DB)]
    end

    %% Capa Cliente
    subgraph Client_Presentation [Capa de Visualización]
        F[Dynamic Web Dashboard] -->|Async Fetch / JS| E
    end
```

### 🛰️ Desglose de Capas Tecnológicas

*   **Capa Edge (Python & Hardware):** Orquestación en Raspberry Pi 4 encargada de la lectura cíclica de sensores, conversión de magnitudes físicas a digitales, estructuración de payloads y manejo de políticas de reintento de transmisión mediante protocolos de red estándar.
*   **Capa de Ingesta (PHP Gateway):** Script de backend optimizado para recibir transmisiones asíncronas remotas. Valida la integridad del paquete de datos, autentica la firma del dispositivo emisor y previene la corrupción de lecturas de telemetría.
*   **Capa de Almacenamiento (MySQL):** Base de datos relacional con esquema optimizado para series temporales (*Time-Series Data*), indexada por marcas de tiempo (`timestamps`) e identificadores de nodos de sensores para garantizar consultas rápidas de históricos.
*   **Capa Web (JavaScript Frontend):** Panel administrativo responsivo que consume los datos de forma asíncrona, actualizando gráficos y métricas meteorológicas en tiempo real sin recargar la interfaz del usuario.

---

## ⚙️ Ciclo de Vida de la Telemetría (Secuencia de Eventos)

Este flujo detalla cómo se gestiona un dato ambiental desde el hardware periférico hasta la renderización gráfica del usuario final.

```mermaid
sequenceDiagram
    autonumber
    participant Sensores as Sensores Periféricos
    participant RPi as Raspberry Pi 4 (Python Core)
    participant Server as PHP Backend Gateway
    participant DB as MySQL Database
    participant UI as Dashboard (JavaScript)

    Sensores->>RPi: Lectura de Variables Ambientales
    Note over RPi: Procesamiento en el Borde,<br/>Formateo de Payload e hilos de red
    RPi->>Server: HTTP POST /api/telemetry (Secure Token)
    Server->>Server: Sanitización de Datos y Reglas de Negocio
    Server->>DB: INSERT INTO logs_ambientales (Timestamp, Valores)
    
    rect rgb(245, 245, 245)
        Note over UI, DB: Actualización Asíncrona en Tiempo Real
        UI->>DB: Consulta Periódica de Último Estado
        DB-->>UI: Dataset de Telemetría Reciente
        UI->>UI: Refresco Dinámico de Gráficas en Pantalla
    end
```

---

## 🛠️ Stack Tecnológico y Criterios de Selección


| Componente | Tecnología | Rol Crítico en el Sistema |
| :--- | :--- | :--- |
| **Edge Hardware** | Raspberry Pi 4 | Computación en el borde con capacidad de procesamiento multihilo y conectividad de red nativa. |
| **Edge Software** | Python | Controladores de hardware eficientes, manipulación de GPIOs y manejo de librerías HTTP orientadas a la automatización. |
| **Ingestion Engine**| PHP | Endpoint API liviano, alta compatibilidad con servidores web estándar y procesamiento rápido de peticiones HTTP de entrada. |
| **Database** | MySQL | Motor relacional robusto para el almacenamiento indexado de históricos de variables ambientales con alta consistencia. |
| **Presentation** | JavaScript (Puro / AJAX) | Renderizado asíncrono y manipulación del DOM en tiempo real para reflejar los cambios climáticos de forma inmediata. |

---

## 🚀 Desafíos de Ingeniería IoT Resueltos

*   **Robustez ante Pérdida de Conectividad:** Diseño conceptual de un script en el borde que implementa búferes locales temporales en caso de caídas de red, evitando la pérdida de telemetría crítica antes del envío HTTP.
*   **Optimización de Almacenamiento Cronológico:** Estructuración de tablas en MySQL enfocadas en series de tiempo, aplicando tipos de datos optimizados (ej. `FLOAT` de precisión fija para temperaturas) para mitigar el crecimiento excesivo de la base de datos.
*   **Consumo Asíncrono de Recursos:** Implementación de consultas asíncronas desacopladas desde el frontend mediante JavaScript, reduciendo la carga del servidor de base de datos en comparación con las arquitecturas tradicionales de recarga completa de página.

---

## 🛡️ Prácticas de Seguridad y Estabilización

*   **Autenticación de Dispositivos (Edge Auth):** Validación de peticiones HTTP en el servidor mediante tokens de seguridad únicos por nodo, bloqueando payloads maliciosos o lecturas de hardware no autorizado.
*   **Sanitización Automática:** Filtrado y conversión forzada de tipos de datos en el backend de PHP para neutralizar vectores de ataque por inyección de código a través de los canales de sensores.
