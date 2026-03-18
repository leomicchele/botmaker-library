# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Herramienta de debugging/demo para la librería **Botmaker WebChat Core** con autenticación JWT. Es un proyecto del Gobierno de la Ciudad de Buenos Aires (GCBA). El proyecto consiste en un único archivo HTML estático (`index_deployed_13-02-26.html`) sin sistema de build, sin dependencias npm, y sin framework.

## Development

No hay sistema de build, linting ni tests automatizados. El archivo HTML se abre directamente en el navegador o se despliega como archivo estático.

**Dependencia externa cargada por CDN:**
- BotmakerWebchatCore v1.5 desde `storage.googleapis.com/m-infra.appspot.com/public/botmaker/webchatcore/webchatcore-v1.5.js`
- Usa integridad SRI (Subresource Integrity) con hash SHA-384

## Architecture

El archivo HTML contiene todo embebido: CSS, markup y JavaScript vanilla (ES6+).

### API de WebChat Core utilizada

- `BotmakerWebchatCore.createWithJWT(token)` — inicializa la instancia con JWT
- `webChatCore.init()` — establece la conexión
- `webChatCore.sendMessage(text)` — envía mensajes de texto
- `webChatCore.sendLocation(lat, lng)` — envía ubicación
- `webChatCore.sendMedia(file, progressCallback)` — sube archivos multimedia
- `webChatCore.bmSetVariables(vars)` — setea variables del bot
- `webChatCore.bmInfo()` — obtiene información del bot
- `webChatCore.close()` — cierra la conexión

### Callbacks registrados

`onMessage`, `onTextMessage`, `onVoiceMessage`, `onConnection`, `onDisconnection`, `onError`, `onClose` — todos logean actividad en el panel de log de la UI.

### Funcionalidades de la demo

- Conexión/desconexión JWT con validación de token (parseo base64 del payload)
- Envío de mensajes de texto y ubicación
- Upload de archivos multimedia (imagen, audio, video, archivos) con barra de progreso
- Gestión de variables del bot (set/get)
- Panel de log con timestamps para debugging
