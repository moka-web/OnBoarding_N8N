# Proyecto: Asistente de Clima con n8n + Telegram

> Aprendiendo automatización con n8n mientras construís soluciones reales.

---

## ¿Qué es n8n?

n8n es una herramienta de automatización de código abierto que te permite conectar diferentes servicios y APIs sin (o con poco) código. Es como un "puente" que conecta servicios que no se conocen entre sí.

**¿Por qué usar n8n?**
- Visual: ves el flujo como una serie de nodos conectados
- Flexible: podés usar JavaScript cuando necesités lógica personalizada
- Potente: cientos de integraciones listas para usar (Telegram, Slack, Google Sheets, etc.)

---

## Conceptos Clave

### 1. Trigger (Disparador)
Es el evento que inicia tu flujo. Sin un trigger, nada pasa.

**Tipos principales:**
- **Manual**: ejecutás el flujo vos (ideal para probar)
- **Schedule**: se ejecuta en horarios fijos (tipo un cron)
- **Webhook**: se activa cuando recibe una petición HTTP externa

### 2. Nodos (Nodes)
Cada cajita en n8n es un nodo. Cada uno tiene una función específica:
- **HTTP Request**: para consumir APIs externas
- **Code**: para lógica personalizada en JavaScript
- **Telegram**: para enviar mensajes por Telegram
- Y cientos más...

### 3. Flujo de Datos y Expresiones
n8n pasa datos entre nodos usando un array llamado `items`. Cada `item` tiene una propiedad `.json`.

**Para acceder a datos del nodo anterior:**
```
{{ $node["Nombre del Nodo"].json["campo"]["subcampo"] }}
```

**En código JavaScript:**
```javascript
const temp = items[0].json.current_weather.temperature;
```

### 4. Credenciales
Son las "llaves" para acceder a servicios externos (API keys, tokens, passwords). n8n las guarda de forma segura y las podés reutilizar en varios flujos.

---

## Mi Primer Workflow: Clima + Telegram

Este workflow consulta el clima actual y te manda una recomendación por Telegram. Acá te muestro cómo se arma paso a paso:

### El Flujo (Visualmente)
```
[Trigger Manual] → [HTTP Request: Weather API] → [Code: Lógica] → [Telegram: Enviar mensaje]
```

### Paso 1: El Trigger
- **Nodo**: `On clicking 'Test Workflow'`
- **Qué hace**: Inicia el flujo cuando vos apretás el botón de play en n8n
- **Concepto**: Es el punto de entrada del evento

### Paso 2: Consultar el Clima (HTTP Request)
- **Nodo**: `HTTP Request`
- **Método**: `GET`
- **URL**: `https://api.open-meteo.com/v1/forecast?latitude=-36.77&longitude=-59.85&current_weather=true`
- **Qué hace**: Consulta el clima actual en tu ubicación (Buenos Aires)
- **Salida**: Un JSON con la información del clima, incluyendo `current_weather.temperature`

**Nota**: Open-Meteo es gratuita y no necesita API key. ¡Excelente para aprender!

### Paso 3: Procesar la Información (Code Node)
- **Nodo**: `Code` (Modo: Run Once for All Items)
- **Lenguaje**: JavaScript

```javascript
// Acceso a los datos del nodo anterior
const temp = items[0].json.current_weather.temperature;

// Lógica condicional según la temperatura
const recomendacion = (temp < 15) 
  ? `Hace frío (${temp}°C), ponete un buzo.` 
  : `Está lindo (${temp}°C), mandale remera.`;

// Enriquecer el JSON de salida
items[0].json.myMessage = recomendacion;

return items;
```

**Concepto clave**: Manipulación de objetos JSON y lógica programática. Acá es donde le das "inteligencia" a tu flujo.

### Paso 4: Enviar por Telegram (Telegram Node)
- **Nodo**: `Telegram`
- **Acción**: Send Message
- **Credenciales**: Necesitás un bot token de Telegram (obtenelo hablando con @BotFather)
- **Mensaje**: Usás la expresión `{{ $node["Code"].json["myMessage"] }}` para enviar la recomendación

**Concepto clave**: Las credenciales se configuran una sola vez y se reutilizan. El mensaje se arma dinámicamente basado en el paso anterior.

---

## Cómo funciona: De la teoría a la práctica

| Concepto Teórico | Nodo Real en tu Workflow | Qué aprendiste |
|------------------|-------------------------|----------------|
| **Trigger** | `On clicking 'Test Workflow'` | El flujo necesita un evento que lo inicie |
| **API Consumption** | `HTTP Request` a Open-Meteo | Cómo consumir APIs externas y recibir JSON |
| **Data Flow** | Los datos fluyen de izquierda a derecha | Cada nodo recibe los datos del anterior en `items[0].json` |
| **Expressions** | `{{ $node["Code"].json["myMessage"] }}` | Cómo referenciar datos de nodos anteriores |
| **Custom Logic** | `Code` node con JavaScript | Cuándo usar código vs. nodos predefinidos |
| **Integration** | `Telegram` node | Cómo conectar n8n con servicios externos usando credenciales |
| **Persistence** | Docker + volumen `./n8n_data` | Tus flujos y credenciales se guardan aunque reinicies |

---

## Próximos pasos sugeridos

Una vez que domines este workflow básico, podés probar:

1. **Cambiar el Trigger**: En lugar de manual, usá un **Schedule Trigger** para que te llegue el clima todas las mañanas a las 7 AM
2. **Agregar más datos**: Open-Meteo da más info (humedad, velocidad del viento). Agregalos al mensaje
3. **Múltiples destinatarios**: Mandá el mensaje a un grupo de Telegram en lugar de un chat individual
4. **Manejo de errores**: ¿Qué pasa si la API de clima no responde? Investigá el nodo **Error Trigger**
5. **Webhooks**: Configurá un webhook para que el flujo se active cuando llueva (usando una API de pronóstico extendido)

---

## Configuración del Entorno

Este proyecto usa Docker Compose para correr n8n localmente:

```bash
docker-compose up -d
```

n8n va a estar disponible en `http://localhost:5678`

Los datos se persisten en la carpeta `./n8n_data` gracias al volumen configurado.

---

*Documento generado para fines educativos - Aprendiendo automatización con n8n*  
*Recordá: la mejor forma de aprender es rompiendo cosas y volviéndolas a armar* 🚀