# 📌 Workflow n8n: Evolution API Autoresponder (por HTTP)

## 🧾 Descripción
Automatización avanzada y nativa para n8n. Escucha mensajes provenientes de Evolution API, valida que sean mensajes de usuarios reales (filtrando enviados por el bot o eventos de sistema) y les responde simulando escritura (delay) usando una petición HTTP directa. No requiere extensiones de la comunidad.

## ⚙️ Funcionamiento
1. **Webhook Entrante**: Opera como punto de entrada escuchando en la ruta `/whatsapp-webhook`.
2. **Nodo IF (Filtro)**: Valida dos condiciones clave para no crear un bucle de respuestas:
   - Que el evento sea estrictamente el ingreso de un nuevo mensaje (`messages.upsert`).
   - Que el mensaje recibido no haya sido disparado desde tu propio número/bot (`fromMe = false`).
3. **Petición HTTP**: Toma el ID (número) de la persona, simula un estado de "escribiendo" en WhatsApp por 1200ms y manda el texto como un POST request nativo a la API de Evolution. 

## 📥 Entradas (si aplica)
- `URL de Envío`: cadena → Debe ser `https://TU_DOMINIO_EVOLUTION.com/message/sendText/TU_INSTANCIA`.
- `API Key`: Header → Credencial configurada en n8n como Header Auth (Clave `apikey`).
- `remoteJid`: string → Número de contacto tomado de `{{ $json.body.data.key.remoteJid }}`.
- `text`: string → Mensaje de respuesta, actualmente: "¡Hola! Mensaje recibido y procesado correctamente."

## 📤 Salidas (si aplica)
- `Confirmación del POST`: JSON → Devuelve código HTTP `200` y el payload de Evolution API si se despachó el mensaje con éxito.

## 🚀 Uso básico
1. Importa (o copia y pega) en n8n el archivo `prueba1.json`.
2. Dale doble clic al nodo **Enviar Respuesta (HTTP)**.
3. Modifica la `url` en los parámetros superiores asegurándote de usar tu dominio de Evolution y el nombre de tu instancia.
4. En **Authentication**, crea una credencial tipo "Header Auth", coloca en Name `apikey` y en Value la Global API key de Evolution.
5. Copia la Test URL del **Webhook Entrante** y configúralo en Evolution API para recibir los eventos.

## ⚠️ Consideraciones
- **Dependencia 0**: Al usar nodos HTTP Request y condicionales lógicos (IF), este workflow sobrevivirá sin problemas a cualquier actualización de n8n. No fallará por falta de paquetes de la comunidad.
- Si modificas el campo JSON del HTTP Request, cuida estrictamente la puntuación y las comillas para evitar que el JSON se rompa.
- Asegúrate de poner correctamente la clave en el Header Auth o la petición dará un error `401 Unauthorized`.
