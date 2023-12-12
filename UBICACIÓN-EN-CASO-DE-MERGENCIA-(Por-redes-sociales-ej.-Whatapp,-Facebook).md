# **Enviar mensajes sin formato**

Puedes usar la API para enviar los siguientes tipos de mensajes sin formato:

    * Texto
    * Reacción
    * Contenido multimedia
    * Ubicación
    * Contactos
    * Interactivos
    * Mensajes de direcciones

Todos estos tipos de mensajes, excepto los mensajes de reacción, se pueden designar como una [respuesta](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-messages/#replies), lo que hace que el mensaje entregado aparezca junto a una burbuja contextual en la que se muestra el contenido del mensaje al que estás respondiendo.

## Sintaxis de la solicitud

Usa el punto de conexión POST [Número de teléfono de WhatsApp Business > Mensajes](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages) para enviar mensajes sin formato a los clientes:

`POST /<WHATSAPP_BUSINESS_PHONE_NUMBER/messages`

## **Cuerpo de POST**

Todas las solicitudes de mensajes sin formato utilizan el siguiente formato de objeto.

``` 
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "<TO>",
  "type": "<TYPE>",
  
  /* TEXT MESSAGES ONLY */
  "text": {<TEXT>}

  /* REACTION MESSAGES ONLY */
  "reaction": {<REACTION>}

  /* MEDIA MESSAGES ONLY. FOR EXAMPLE, FOR IMAGE MEDIA: */
  "image": {<IMAGE>}

  /* LOCATION MESSAGES ONLY */
  "location": {<LOCATION>}

  /* CONTACTS MESSAGES ONLY */
  "contacts": {<CONTACTS>}

  /* INTERACTIVE MESSAGES ONLY */
  "interactive": {<INTERACTIVE>}
} 
```
Phone Number Formats

Plus signs (+), hyphens (-), parenthesis ((,)), and spaces are supported in send message requests.

We highly recommend that you include both the plus sign and country calling code when sending a message to a customer. If the plus sign is omitted, your business phone number's country calling code is prepended to the customer's phone number. This can result in undelivered or misdelivered messages.

For example, if your business is in India (country calling code 91) and you send a message to the following customer phone number in various formats:

![imagen](https://github.com/FernandoOjeda/security/assets/39388146/4f95b69a-45b2-4ecb-9976-334de9316773)


**Mensajes de texto**

Para enviar un mensaje de texto, haz una llamada POST a /PHONE_NUMBER_ID/messages y adjunta un objeto de mensaje con type=text. Luego, agrega un [objeto text](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#text-object).


Ejemplo de solicitud:

![imagen](https://github.com/FernandoOjeda/security/assets/39388146/d69ef233-2937-49db-9eee-965f95093eb0)

A successful response includes an object with an identifier prefixed with wamid. Use the ID listed after wamid to track your message status.

![imagen](https://github.com/FernandoOjeda/security/assets/39388146/d0899fde-6ea7-41eb-acaa-892eaa08f376)


**Mensajes de ubicación**

Para enviar mensajes de ubicación, haz una llamada POST a /PHONE_NUMBER_ID/messages y adjunta un objeto message con type=location. Luego, agrega un [objeto location](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#location-object).



Ejemplo de solicitud:

![imagen](https://github.com/FernandoOjeda/security/assets/39388146/4b076253-ddf9-4613-9508-2748dbcaaf43)



Reference:

[Send Message Using WhatApp](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-messages/)

