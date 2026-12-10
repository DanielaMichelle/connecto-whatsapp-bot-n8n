# connecto-whatsapp-bot-n8n

Bot de WhatsApp con IA para negocios locales, construido en n8n.

> **Demo con caso ficticio.** El ejemplo es "Estudio Kuyay Pilates", un negocio inventado para mostrar cómo funciona. No es un cliente real y este repositorio no contiene datos de clientes.

<!-- Video de la demo: pegar aquí el enlace (YouTube, no listado) -->

## Qué hace

- Responde consultas del negocio (servicios, precios, horarios y políticas) usando solo la información de una ficha. Si algo no está ahí, no lo inventa.
- Mantiene un tono definido para el negocio y recuerda la conversación (últimos 10 mensajes).
- Pide de a una cosa los datos para reservar: nombre, día y horario, y si tiene alguna lesión.
- Pasa la conversación a una persona cuando corresponde (consultas de salud, descuentos, reclamos o si el cliente lo pide). Guarda los datos en un Google Sheet y deja de responder en ese chat.

## Cómo funciona

1. **Recepción y seguridad:** el webhook recibe el mensaje, verifica la firma HMAC (si es inválida, lo descarta y avisa por Telegram) y evita procesar reenvíos duplicados con la idempotency key.
2. **Normalización:** convierte el mensaje a un formato estándar (teléfono, mensaje, nombre).
3. **Buffer de ráfagas:** si la persona manda varios mensajes seguidos, espera 8 segundos y los junta en uno solo.
4. **¿Chat silenciado?:** consulta en el Sheet si el chat ya fue derivado a una persona. Si lo fue, el bot no responde.
5. **Respuesta con IA:** un agente con la ficha del negocio, memoria y salida estructurada (respuesta, derivar, motivo, resumen y datos) genera la respuesta y se envía por WhatsApp.
6. **Derivación:** si el agente decide derivar, guarda el lead en el Sheet para que lo atienda la instructora.

## Tecnologías

n8n · Kapso (API de WhatsApp sobre Meta) · OpenAI (modelo configurable; dentro del flujo hay una nota con las pruebas de otros modelos) · Google Sheets · n8n Data Tables · Telegram

## Qué necesitas para importarlo

- **Credenciales en n8n:** OpenAI, Google Sheets (OAuth2), Header Auth de Kapso, Crypto (secreto para validar la firma del webhook) y Telegram.
- **Dos Data Tables:** `buffer_mensajes` (columnas `telefono`, `mensaje`) e `idempotencia` (columna `idempotency_key`). Hay que volver a elegirlas en cada nodo que las usa.
- **Un Google Sheet** con estos encabezados en la primera fila: `telefono`, `fecha`, `nombre`, `horario_preferido`, `interes`, `lesion_o_condicion`, `derivado`, `motivo`, `resumen`.
- **Reemplazar los marcadores:** `TU_PHONE_NUMBER_ID` (URL de Kapso), `TU_ID_DE_GOOGLE_SHEET` (los dos nodos de Sheets) y `TU_CHAT_ID_DE_TELEGRAM`.
- **Configurar el webhook** de n8n (ruta `whatsapp-bot-demo`) en Kapso.

## Cómo probarlo

1. En n8n, ve a **Workflows → Import from file** y elige `workflow.json`.
2. Completa los requisitos de arriba.
3. Activa el flujo y envía un mensaje de prueba por WhatsApp.

## Autora

Daniela Infantes Juárez · Ingeniera de Sistemas · Automatización con n8n · Arequipa, Perú  
LinkedIn: https://www.linkedin.com/in/daniela-infantes-juarez/
