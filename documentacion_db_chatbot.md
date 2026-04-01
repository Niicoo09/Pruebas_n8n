# 📌 Base de Datos para Chatbot WhatsApp

## 🧾 Descripción
Estructura de base de datos PostgreSQL diseñada para gestionar clientes potenciales (leads) y almacenar el historial de sus conversaciones de WhatsApp (interacciones) mediante un agente automatizado.

## ⚙️ Funcionamiento
El sistema divide la información en dos esquemas organizados: `leads` para datos del contacto y `interactions` para el flujo de mensajes. Ambos se relacionan mediante una clave foránea que enlaza los mensajes con su respectivo cliente.

## 📥 Estructura de Tablas (Entradas)

### Esquema `leads` | Tabla `clients`
Almacena la identidad y datos de localización de los usuarios.

- `id`: integer → Identificador único autoincremental (Clave Primaria).
- `wa_number`: varchar(50) → Número de WhatsApp con prefijo. Identificador principal (Único).
- `nombre_completo`: varchar(255) → Nombre completo del cliente.
- `direccion`: text → Dirección física o calle.
- `localidad`: varchar(150) → Ciudad o municipio de residencia.
- `codigo_postal`: varchar(20) → Código postal.
- `created_at`: timestamp → Fecha de creación del registro.
- `updated_at`: timestamp → Fecha de la última modificación de los datos.

### Esquema `interactions` | Tabla `chat_history`
Almacena la trazabilidad de cada mensaje recibido o enviado.

- `id`: integer → Identificador único autoincremental del mensaje (Clave Primaria).
- `client_id`: integer → Identificador del cliente vinculado (Clave Foránea hacia `leads.clients`).
- `wa_message_id`: varchar(255) → ID nativo del mensaje proporcionado por la API de WhatsApp (Único).
- `direction`: varchar(10) → Dirección del mensaje. Valores comunes: `inbound` (usuario a bot) o `outbound` (bot a usuario).
- `message_content`: text → Contenido textual del mensaje.
- `created_at`: timestamp → Fecha y hora exacta del envío/recepción.

## 🚀 Uso básico
Consulta para que el chatbot recupere los últimos 5 mensajes de un contacto por su número:

```sql
SELECT c.nombre_completo, h.direction, h.message_content
FROM leads.clients c
JOIN interactions.chat_history h ON c.id = h.client_id
WHERE c.wa_number = '34600112233'
ORDER BY h.created_at DESC
LIMIT 5;
```

## ⚠️ Consideraciones
- **Borrado seguro**: Al eliminar a un cliente de `leads`, todo su historial en `interactions` se purgará automáticamente gracias al `ON DELETE CASCADE`.
- **Filtro antiduplicados**: La restricción `UNIQUE` en `wa_message_id` previene que llamadas dobles de la API (webhooks) inserten el mismo mensaje dos veces.
- **Estandarización**: Es fundamental guardar el `wa_number` siempre bajo el mismo formato (por ejemplo, con prefijo internacional pero sin el signo `+`).
