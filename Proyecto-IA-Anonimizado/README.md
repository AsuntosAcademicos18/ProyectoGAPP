# 🏛️ Anexo Técnico: Sistema Desacoplado de Gestión Documental con IA

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_LPU-F26522?style=for-the-badge&logo=groq&logoColor=white)
![Llama 3.3](https://img.shields.io/badge/Llama_3.3_8B-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power_Automate-0078D4?style=for-the-badge&logo=powerautomate&logoColor=white)

> **Nota Académica e Institucional:** Este repositorio constituye el Anexo Técnico del artículo académico titulado **Innovación pública mediante IA generativa: Arquitecturas desacopladas para la gestión documental territorial**. Por políticas de ciberseguridad, protección de datos (Ley 1581) y reserva del sumario institucional de la [ENTIDAD ANONIMIZADA], el código fuente presentado ha sido **sanitizado**. Las credenciales, *API Keys*, URLs de producción y datos de funcionarios han sido reemplazados por variables de entorno y datos ficticios.

---

## 1. Arquitectura del Sistema (Diagrama de Flujo)

El siguiente diagrama detalla la orquestación completa. Se destaca cómo el entorno de Microsoft 365 actúa como capa de persistencia y visualización, mientras que el procesamiento cognitivo se delega a una infraestructura externa de alto rendimiento.

```mermaid
graph TD
    subgraph "Capa de Orquestación y Persistencia (Microsoft 365)"
    A[Power Apps: Interfaz y Captura] --> B[Power Automate: Orquestador Central]
    B --> H[(SharePoint: Registro y Almacenamiento)]
    end

    B -- "1. Petición HTTP (PDF + Metadata)" --> C

    subgraph "Capa de Integración y Lógica (Middleware en Node.js)"
    C[Endpoint API REST] --> D[Knor: Validación de Esquema JSON]
    C --> E[Inyección de Prompt Sistémico]
    end

    subgraph "Capa Cognitiva de Alta Velocidad"
    D --> F[Groq API: Motor de Inferencia]
    E --> F
    F --> G[Llama 3.3 8B: Generación de Resumen y Tags]
    end

    G -- "Respuesta Estructurada" --> C
    C -- "2. HTTP Response (JSON con resultados)" --> B
    B -- "3. Actualización de Registro: Resumen y Palabras Clave" --> H

```

## 2. Manual de Usuario (Guía Visual de Operación)

La interfaz de usuario fue diseñada bajo el principio de **abstracción arquitectónica**. El funcionario de la [ENTIDAD ANONIMIZADA] no interactúa con líneas de código, ni percibe el enrutamiento de datos hacia servidores externos; todo el ciclo de vida del documento ocurre dentro del entorno seguro y familiar de Power Apps y Microsoft 365.

### 2.1. Interfaz de Captura y Validación Documental
El sistema actúa como el primer anillo de seguridad. La interfaz valida en tiempo real la integridad de la carga, restringiendo la extensión de los archivos exclusivamente a formato `.pdf` y garantizando que se procese un único documento por transacción para no saturar la ventana de contexto del modelo de inteligencia artificial.

![Pantalla de Captura y Validación](docs/img/01-captura-validacion.png)

### 2.2. Visualización de Resultados en Tiempo Real
Una vez el usuario autorizado envía el acta, el sistema entra en un estado de procesamiento. En cuestión de segundos, la interfaz consulta el registro actualizado en SharePoint y renderiza en pantalla el **Resumen Ejecutivo** y las **Palabras Clave** generadas semánticamente por Llama 3.3, permitiendo al funcionario validar la extracción cognitiva inmediatamente.

![Visualización de Resultados](docs/img/02-resultados-ia.png)

### 2.3. Integración de Power Automate a través de HTTP Request
Esta integración de _Power Platform_ con el _middleware_ externo, permite consolidar la eficiencia en el uso de recursos, al permitir que dicha solicitud sea centralizada a través de una única cuenta _Premiun_ (efecto _funnel_), en vez de agotar créditos con varias cuentas que usen instrumentos nativos para buscar el mismo resultado.

![integración entre Power Automate y HTTP Request](docs/img/03-comparación-arquitecturas.png)

### 2.4. Escenarios en el flujo de ejecución de Power Automate
La velocidad de respuesta en la entraga del resultado final, está asociado a las condiciones en las que se integran la solicitud del flujo (HTTP Request), el motor de inferencia en Groq y el servicio ConsoleCron. Cada solicitud en Power Automate se ejecuta en dos partes consecutivas, la primera envía la solicitud y la segunda recibe el resultado para disponerlo en el repositorio de SharePoint. Los flujos 1 al 4, evidencian el par de corridas (1-2 y 3-4) en los que la primera solicitud se tarda algunos segundos (0:55 y 2:11) como consecuencia del arranque en frío dado que ConsoleCron no estaba manteniendo el motor de inferencia en alerta permanente. Las ejecuciones 5 a 8, evidencian dos pares de corridas en donde las demoras son significativamente mínimas en la primera solicitud (4 segundos ambas) dado que el motor de inferencia ha sido encendido previamente en la corrida anterior. La ejecución 9, vuelve a tener una latencia alta (34 segundos), debido a que, por desuso, el motor de inferencia se ha apagado nuevamente. Finalmente, la ejecución 11, a pesar de estar alejada —en tiempo— de la anterior, se ejecuta en sólo 4 segundos, dado que, para esta corrida, ConsoleCron está manteniendo el motor de inferencia en alerta constante (encendido).

![Escenarios en el flujo](docs/img/04-escenarios-flujos.png)

## 3. Fragmentos de Código Clave (Middleware en Node.js)

A continuación, se exponen los componentes críticos desarrollados en el microservicio (alojado y ejecutado externamente) que garantizan la integridad de los datos y el procesamiento cognitivo mediante el modelo fundacional Llama 3.3 (8B). Por motivos de ciberseguridad, **el código ha sido sanitizado** y las credenciales se manejan estrictamente a través de variables de entorno (`process.env`).

### 3.1. Validación Estricta con Librería Knor
Para evitar "alucinaciones estructurales" o el procesamiento de cargas de datos corruptas desde Microsoft 365, se implementó la librería `knor` en el endpoint de recepción. Esto garantiza que el JSON entrante cumpla con un esquema riguroso antes de consumir recursos de inferencia.

```javascript
const { k } = require('knor');

// Definición del esquema estricto esperado desde Power Automate
const actaSchema = k.object({
    idActa: k.string().required(),
    fechaComite: k.string().required(), // Formato ISO 8601
    textoExtraido: k.string().min(100).required(), // Previene el envío de PDFs en blanco
    usuarioRemitente: k.string().email()
});

// Middleware de validación en la ruta POST
function validarPayload(req, res, next) {
    const validacion = actaSchema.validate(req.body);
    if (!validacion.isValid) {
        console.warn(`Intento de carga inválida por: ${req.body.usuarioRemitente || 'Desconocido'}`);
        return res.status(400).json({ 
            error: "Estructura de datos inválida. Transacción abortada.", 
            detalles: validacion.errors 
        });
    }
    next();
}
```

### 3.2. Prompt Engineering Sistémico
El comportamiento del modelo de inteligencia artificial se controla mediante instrucciones precisas (System Prompt) que enmarcan su rol institucional. Esta parametrización es vital para adaptar un modelo de propósito general a las rigurosidades del derecho administrativo público.

```javascript
const construirPromptSistemico = () => {
    return `
    Actúas como un experto analista documental de la [ENTIDAD ANONIMIZADA] 
    de la administración pública [PAÍS ANONIMIZADO]. Tu objetivo es analizar el texto extraído 
    de actas de comité y extraer información estratégica con precisión quirúrgica.
    
    Reglas de extracción obligatorias:
    1. Redacta un 'resumenEjecutivo' de máximo 150 palabras. Mantén un tono formal, 
       objetivo y elimina el ruido conversacional.
    2. Identifica los compromisos o decisiones principales y menciónalos explícitamente.
    3. Extrae un arreglo de 'palabrasClave' (máximo 5 términos técnicos) relevantes 
       para la indexación en repositorios históricos.
    
    Restricción de Formato: Debes responder ÚNICA y EXCLUSIVAMENTE con un objeto JSON válido.
    `;
};
```
### 3.3. Petición HTTP a la API de Groq
El núcleo de la extrapolación de la carga cognitiva. Se establece una conexión asíncrona segura con la API de Groq, forzando la salida del modelo Llama 3.3 a un formato JSON estructurado que luego será devuelto a Power Automate.

```javascript
const procesarConLlama = async (textoActa) => {
    const url = '[https://api.groq.com/openai/v1/chat/completions](https://api.groq.com/openai/v1/chat/completions)';
    
    // Configuración del Payload para el modelo Open Source
    const payload = {
        model: "llama-3.3-8b-versatile",
        messages: [
            { role: "system", content: construirPromptSistemico() },
            { role: "user", content: `Analiza el siguiente texto del acta: ${textoActa}` }
        ],
        temperature: 0.1, // Temperatura baja (0.1) para maximizar la determinancia y evitar alucinaciones
        response_format: { type: "json_object" } // Forzar estructura para SharePoint
    };

    try {
        const response = await fetch(url, {
            method: 'POST',
            headers: {
                'Authorization': `Bearer ${process.env.GROQ_API_KEY}`, // Sanitizado por seguridad
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(payload)
        });

        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }

        const data = await response.json();
        return JSON.parse(data.choices[0].message.content); // Retorno del JSON limpio
        
    } catch (error) {
        console.error("[CRITICAL] Error en inferencia LPU Groq:", error);
        throw new Error("Fallo en la comunicación con el motor cognitivo.");
    }
};
```
### 3.4. Estrategia de Disponibilidad: Mitigación del "Cold Start"
Uno de los mayores retos en arquitecturas *Serverless* (sin servidor) es la latencia inicial cuando el contenedor del microservicio entra en estado de hibernación por inactividad (*Cold Start*). Para la administración pública, un retraso de 15 a 30 segundos en la primera consulta del día genera una mala experiencia de usuario.

Para solucionar esto sin incurrir en costos de "concurrencia provisionada", se integró **ConsoleCron** como estrategia *Keep-Alive*.

**Configuración del Ping Automatizado:**
Se programó una tarea (Cron Job) que realiza una petición de tipo `HEAD` o un `GET` de bajísimo peso al servidor cada 10 minutos. Esto mantiene el entorno de ejecución Node.js permanentemente "caliente" en la memoria del servidor.

```yaml
# Configuración del Job en ConsoleCron (Formato de expresión Cron)
Nombre del Job: Keep-Alive-Middleware-Envigado
Frecuencia: */10 * * * * # Se ejecuta cada 10 minutos
Endpoint URL: [https://api-middleware-envigado.com/ping](https://api-middleware-envigado.com/ping)
Método HTTP: GET
```

## 4. Visualización y analítica
El agrupamiento esquematizado de la información favorece la consulta de resultados históricos, especialmente a la hora de asignar filtros de búsqueda que permiten la extracción de datos puntuales, sin importar que tan antiguos sean y sin la necesidad de aludir a la memoria humana para llegar a ellos. Este panel de visualización ubica la sección de filtros por categorías especiales y tiempo que favorecen la búsqueda histórica y relevante de actas o metadatos (resúmenes y palabras clave) almacenados en los repositorios. El **recuadro 1** contiene los filtros que permiten la búsqueda histórica de la reunión con su respectiva acta, bien sea por el ID, algún texto específico en el resumen o las palabras clave, la dependencia, el equipo de trabajo o el nombre del funcionario responsable de la reunión. El **recuadro 2** muestra el listado de asistencia de los participantes a la reunión muestra el listado de asistencia a la reunión. El **recuadro 3** deja ver el resumen y las palabras clave extraídas generadas por el modelo Llama 3.3 a través del motor de inferencia Groq. El **recuadro 4** permite visualizar el documento original almacenado en el repositorio de datos en SharePoint de Microsoft 365.

![Visualización de los datos para la toma de decisiones](docs/img/05-visualización-BI.png)

## 5. Matriz de Pruebas de Carga, Estrés y Límites Operativos ($N=30$)

Este anexo técnico documenta el comportamiento empírico del ecosistema tecnológico híbrido y desacoplado durante la fase de validación institucional. Se ejecutó un diseño experimental de límites (*Boundary Testing*) utilizando un banco de pruebas heterogéneo de 30 documentos extraídos del archivo transaccional de la entidad, con el objetivo de evaluar la resiliencia del pipeline de datos, la latencia transaccional extremo a extremo (*end-to-end*) y la tolerancia a fallos en la capa de ingesta perimetral.

### 5.1. Diccionario de Variables (Estructura de la Matriz)

Para interpretar correctamente el banco de pruebas, cada columna de la matriz se define bajo los siguientes criterios técnicos:

*   **ID**: Identificador único correlativo del registro de auditoría del sistema corporativo.
*   **Nombre del archivo**: Denominación original del documento PDF cargado en el sistema. Se aplicó una nomenclatura heterogénea y carente de prefijos clave institucionales para validar si la arquitectura dependía de metadatos nominales para su enrutamiento lógico.
*   **Tamaño (Kb)**: Peso del archivo en Kilobytes, utilizado como variable independiente para analizar la correlación entre el volumen del payload de entrada y la latencia computacional.
*   **Característica física**: Descriptor del estado del soporte original y el método de captura del archivo (digital nativo, escaneado digitalizado, impresión en soportes cromáticos degradados o texto manuscrito).
*   **Grupo**: Categorización taxonómica de la muestra. Dividida de forma simétrica en tres grupos de 10 unidades:
    *   *Acta*: Grupo objetivo sobre el cual se evalúa la extracción sintáctica.
    *   *Legal* y *Variado*: Grupos de control estratégico para verificar que la ventana de inferencia maneje estructuras sintácticas imprevistas o ignore la síntesis según las directrices del prompt.
*   **Hora de envío**: Estampa de tiempo exacta (HH:MM:SS) en la que Power Automate dispara la petición `HTTP Request` hacia el middleware externo.
*   **Tiempo de preprocesamiento (ms)**: Tiempo consumido en milisegundos por el entorno local para la preparación, mapeo y empaquetado inicial del archivo.
*   **Hora de recepción**: Estampa de tiempo exacta (HH:MM:SS) en la que el flujo local recibe la carga útil procesada y estructurada en JSON.
*   **Duración (ms / s)**: Latencia absoluta del ciclo completo de procesamiento (ida y vuelta), medida en milisegundos y segundos respectivamente.
*   **¿Realizó resumen?**: Indicador lógico binario (Sí/No) que dictamina la efectividad y completitud del flujo. Un valor "No" denota una interrupción estructural previa al motor cognitivo.

---

### 5.2. Matriz Completa de Ejecuciones e Inferencia

| ID | Nombre del archivo | Tamaño (Kb) | Característica física | Grupo | Hora de envío | Preprocesamiento (ms) | Hora de recepción | Duración (ms) | Duración (s) | ¿Realizó resumen? |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 14 | 20230626 Acta 1 | 2.926 | Documento impreso en papel color beige | Acta | 16:15:34 | 271 | 16:15:37 | 2.729 | 2,73 | No |
| 15 | 20240216 Acta 5 | 976.0 | Documento impreso en papel color beige escrito a mano | Acta | 16:26:35 | 174 | 16:26:37 | 1.826 | 1,83 | No |
| 16 | 20240712 Acta 9 | 145.0 | Documento digitalizado | Acta | 16:37:51 | 115 | 16:37:53 | 1.885 | 1,89 | Si |
| 17 | 20241217 Acta 14 | 813.0 | Documento digitalizado | Acta | 16:38:28 | 363 | 16:38:31 | 2.637 | 2,64 | Si |
| 18 | Acta 07 | 677.0 | Documento impreso en papel color beige | Acta | 16:40:46 | 141 | 16:40:48 | 1.859 | 1,86 | No |
| 19 | ACTA 1 | 1.32 | Documento digitalizado | Acta | 16:55:32 | 98 | 16:55:34 | 1.902 | 1,90 | Si |
| 20 | ACTA 4. | 1.173 | Documento digitalizado | Acta | 16:56:40 | 206 | 16:56:43 | 2.794 | 2,79 | Si |
| 21 | Acta 08 | 281.0 | Documento digitalizado | Acta | 17:59:14 | 99 | 17:59:15 | 901 | 0,90 | Si |
| 22 | Acta 14 | 461.0 | Documento digitalizado | Acta | 18:01:02 | 180 | 18:01:04 | 1.820 | 1,82 | Si |
| 23 | Acta Comité Interno PP Turismo Sept. 30 2024 | 1.37 | Documento digitalizado | Acta | 18:02:12 | 90 | 18:02:16 | 3.910 | 3,91 | Si |
| 24 | 3  CC-F-239 Solicitud de Adquisiciones - Rev. | 269.0 | Documento digitalizado | Legal | 18:04:56 | 105 | 18:04:59 | 2.895 | 2,90 | Si |
| 25 | 110-20261032 DLLO ECONÓMICO 1439 | 32.0 | Documento impreso en papel color blanco | Legal | 18:05:33 | 89 | 18:05:35 | 1.911 | 1,91 | Si |
| 26 | Cambio Supervisor Mayo 25 Zona 2. | 322.0 | Documento digitalizado | Legal | 18:07:01 | 124 | 18:07:03 | 1.876 | 1,88 | Si |
| 27 | CC-F-044 Designacion Supervisor (1) (1) (9) | 135.0 | Documento digitalizado | Legal | 18:10:21 | 104 | 18:10:23 | 1.896 | 1,90 | Si |
| 28 | CC-F-194 Clausulado Anexo (Persona Jurídica)  (2) (7) | 408.0 | Documento digitalizado | Legal | 18:23:28 | 82 | 18:23:31 | 2.918 | 2,92 | Si |
| 29 | Clausulado anexo convenios de asociacion | 742.0 | Documento digitalizado | Legal | 18:24:43 | 121 | 18:24:46 | 2.879 | 2,88 | Si |
| 30 | CLAUSULADO | 454.0 | Documento digitalizado | Legal | 18:25:19 | 121 | 18:25:22 | 2.879 | 2,88 | Si |
| 31 | Inexistencia Ingles para el trabajo | 157.0 | Documento digitalizado | Legal | 18:26:36 | 86 | 18:26:37 | 914 | 0,91 | Si |
| 32 | INFORME  03-02 A 04-01 | 340.0 | Documento digitalizado | Legal | 18:27:40 | 143 | 18:27:43 | 2.857 | 2,86 | Si |
| 33 | INFORME DE SUPERVISION ACTA 05 | 269.0 | Documento digitalizado | Legal | 18:28:58 | 136 | 18:29:01 | 2.864 | 2,86 | Si |
| 34 | Circular 20260000047 | 433.0 | Documento digitalizado | Variado | 21:04:32 | 220 | 21:04:33 | 780 | 0,78 | Si |
| 35 | CIRCULAR ELECCION COMIISION DE PERSONAL-2026 | 523.0 | Documento digitalizado | Variado | 21:06:10 | 103 | 21:06:12 | 1.897 | 1,90 | Si |
| 36 | Decreto municipal nu?mero 20260000500 de marzo 27 de 2026 | 5.581 | Documento digitalizado | Variado | 21:09:22 | 106 | 21:09:26 | 3.894 | 3,89 | Si |
| 37 | Derecho de Petición | 157.0 | Documento digitalizado | Variado | 21:11:02 | 112 | 21:11:03 | 888 | 0,89 | Si |
| 38 | DocModeloInclusion_NOV2025 | 9.23 | Documento digitalizado | Variado | 21:12:13 | 118 | 21:12:18 | 4.882 | 4,88 | Si |
| 39 | IA para la productividad | 12.707 | Presentación gráfica digitalizada | Variado | 21:14:19 | 97 | 21:14:25 | 5.903 | 5,90 | Si |
| 40 | Informe SDE (3) | 1.493 | Documento digitalizado | Variado | 21:15:50 | 97 | 21:15:53 | 2.903 | 2,90 | Si |
| 41 | M S E CV ATS | 69.0 | Documento digitalizado | Variado | 21:17:19 | 97 | 21:17:20 | 903 | 0,90 | Si |
| 42 | REGLAMENTO DE PRESTACIÓN DE SERVICIOS (2) | 1.068 | Documento digitalizado | Variado | 8:23:19 | 176 | 8:23:22 | 2.824 | 2,82 | Si |
| 43 | Segundo_Auto_de_pruebas_T-11.443.237_anonimizado_100426 | 374.0 | Documento digitalizado | Variado | 8:24:33 | 96 | 8:24:36 | 2.904 | 2,90 | Si |

---

### 5.3. Hallazgos Relevantes y Conclusiones del Banco de Pruebas

Al evaluar analíticamente el comportamiento de la matriz, se desprenden tres hallazgos críticos de ingeniería de software para la administración pública:

#### A. Diagnóstico de la Capa de Exclusión Óptica (Puntos de Falla)
Las únicas ejecuciones fallidas de toda la muestra correspondieron a los **IDs 14, 15 y 18** dentro del grupo de Actas, lo que representa una tasa de error del 10% sobre el total general y del 30% dentro de su categoría. 
> **Causa Técnica:** El factor común de estos registros fue su condición física (*"Documento impreso en papel color beige"* y *"escrito a mano"*). El motor de extracción de texto nativo de la capa low-code en el origen perimetral (Power Automate) no cuenta con algoritmos de binarización adaptativa ni con modelos avanzados de Reconocimiento Inteligente de Caracteres (ICR) para grafía manuscrita. Como consecuencia, el texto no se transformó en un string válido, provocando un objeto JSON de carga útil (*payload*) vacío o corrupto, lo que abortó el flujo antes de que este pudiera consumir tokens en la API de Groq. El microservicio de IA quedó exento de responsabilidad en estas fallas.

#### B. Elasticidad Computacional de la Latencia frente al Peso Documental
El comportamiento de la latencia demuestra una progresión notablemente controlada ante el incremento del tamaño de los archivos, rompiendo la tendencia de degradación exponencial común en arquitecturas monolíticas:
* Archivos livianos de procesamiento directo, como el **ID 34** (433 Kb), alcanzaron ciclos ultra-veloces de **0.78 segundos (780 ms)**.
* Documentos de alta densidad o extensiones gráficas masivas, como el **ID 39** (12,707 Kb) y el **ID 38** (9.23 Kb), resolvieron la ingesta, validación de esquema en la librería Knor, inyección del prompt e inferencia cognitiva en apenas **5.90 segundos** y **4.88 segundos** respectivamente.
Esta estabilidad se atribuye de forma directa a la capacidad de procesamiento en paralelo y la alta tasa de transferencia de tokens por segundo que ofrecen las Unidades de Procesamiento de Lenguaje (LPU) de Groq sobre el modelo Llama 3.3 (8B).

#### C. Desacoplamiento y Robustez Funcional en Grupos de Control
Los grupos de control (*Legal* y *Variado*) obtuvieron una **tasa de procesamiento exitoso del 100%**. Los tiempos medios se mantuvieron estables (2,388 ms para el grupo Legal y 2,777 ms para el grupo Variado), demostrando que el pipeline de datos es agnóstico al contenido sintáctico y formal del documento de entrada. El middleware, potenciado por la librería Knor, mantuvo la inmutabilidad de la estructura relacional de los metadatos JSON de salida, impidiendo "alucinaciones de formato" en el repositorio final de SharePoint.

## 6. Evidencias de Pruebas de Validación (QA) y Rendimiento

Para certificar la viabilidad del sistema antes de su despliegue en el entorno de producción de la Secretaría de Desarrollo Económico, se ejecutó una batería de pruebas de estrés, validación lógica y rendimiento. 

### 6.1. Matriz de Casos de Prueba (Edge Cases)
A continuación, se documentan los escenarios críticos evaluados para garantizar la tolerancia a fallos del ecosistema:

| ID | Componente | Descripción del Escenario | Resultado Esperado | Resultado Obtenido | Estado |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **QA-01** | Power Apps | Carga de archivo con extensión no soportada (`.docx`, `.jpg`). | La interfaz bloquea el botón de envío y alerta al usuario. | Botón inhabilitado. Alerta visual generada correctamente. | ✅ Pass |
| **QA-02** | Middleware (Knor) | Petición HTTP desde Power Automate con un payload incompleto (sin `textoExtraido`). | Knor intercepta y rechaza con HTTP 400 (Bad Request). | API devuelve HTTP 400. Power Automate registra el error y notifica. | ✅ Pass |
| **QA-03** | Motor IA (Groq) | Inferencia de un acta extensa (aprox. 5,000 palabras) evaluando tiempos de respuesta. | Retorno del JSON estructurado en un tiempo < 5 segundos. | Respuesta procesada en 3.2s con formato JSON perfecto. | ✅ Pass |
| **QA-04** | Seguridad (API) | Intento de consumo del *endpoint* externo sin el Token de Autorización válido. | El servidor rechaza la conexión con HTTP 401 (Unauthorized). | Conexión denegada. Protección del microservicio confirmada. | ✅ Pass |

