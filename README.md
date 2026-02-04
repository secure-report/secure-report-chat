# Documentación de Endpoints - Chat

Este documento muestra ejemplos para probar la API de la carpeta `chat`.

Requisitos previos
- Servidor FastAPI corriendo (por defecto en `http://127.0.0.1:8000`).
- MongoDB disponible (puedes levantarlo con `chat/docker-compose.yml`).
- Variables de entorno en `chat/.env`: `MONGO_URI`, `GOOGLE_API_KEY` (si usas la Generative API con API key).

Nota: la API guarda vectores usando `HuggingFaceEmbeddings` y `Chroma`. Para la generación de texto puede usar la Generative API de Google con `GOOGLE_API_KEY` (si está presente) o la integración de `langchain_google_genai` (que requiere ADC si no se usa la ruta por API key).

1) Subir un documento (PDF) - crear un `document_id`

POST /documents/upload?user_id=<user_id>

Postman
- Método: `POST`
- URL: `http://127.0.0.1:8000/documents/upload?user_id=usuario1`
- Body: tipo `form-data` → key `file` (File) → seleccionar PDF

cURL (Git Bash / Terminal)
```bash
curl -X POST "http://127.0.0.1:8000/documents/upload?user_id=usuario1" \
  -F "file=@./documento.pdf"
```

Respuesta esperada (ejemplo):
```json
{
  "document_id": "<uuid>",
  "chunks": 12
}
```

2) Adjuntar documento adicional a un índice existente (append)

POST /documents/append?user_id=<user_id>&document_id=<DOCUMENT_ID>

Postman
- Método: `POST`
- URL: `http://127.0.0.1:8000/documents/append?user_id=usuario1&document_id=<DOCUMENT_ID>`
- Body: tipo `form-data` → key `file` (File) → seleccionar PDF

cURL (Git Bash / Terminal)
```bash
curl -X POST "http://127.0.0.1:8000/documents/append?user_id=usuario1&document_id=abc-123-uuid" \
  -F "file=@./documento_adicional.pdf"
```

Respuesta esperada (ejemplo):
```json
{
  "document_id": "abc-123-uuid",
  "appended_chunks": 15
}
```

Flujo recomendado para múltiples documentos en el mismo índice
1. Subir el primer documento:
```bash
curl -X POST "http://127.0.0.1:8000/documents/upload?user_id=usuario1" \
  -F "file=@./doc1.pdf"
```
Guarda el `document_id` de la respuesta.

2. Adjuntar documentos adicionales con append:
```bash
curl -X POST "http://127.0.0.1:8000/documents/append?user_id=usuario1&document_id=<DOCUMENT_ID>" \
  -F "file=@./doc2.pdf"

curl -X POST "http://127.0.0.1:8000/documents/append?user_id=usuario1&document_id=<DOCUMENT_ID>" \
  -F "file=@./doc3.pdf"
```

3. Hacer chats que busquen en todos los documentos agregados con ese `document_id`.

3) Hacer una consulta de chat

POST /chat

Body JSON (Content-Type: application/json)
```json
{
  "user_id": "usuario1",
  "document_id": "<DOCUMENT_ID_OBTENIDO>",
  "message": "Resume el documento en 3 puntos"
}
```

cURL (Git Bash / Terminal)
```bash
curl -X POST "http://127.0.0.1:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{"user_id":"usuario1","document_id":"<DOCUMENT_ID>","message":"Hola, resume el documento."}'
```

Respuesta esperada (ejemplo):
```json
{
  "answer": "Resumen generado..."
}
```

4) Ver Swagger UI
- URL: `http://127.0.0.1:8000/docs` — puedes usarla para probar formularios y ver los modelos Pydantic.

5) Troubleshooting rápido
- Error 500 relacionado con Google / credenciales: si ves `Your default credentials were not found`, la integración de Google está intentando usar Application Default Credentials (ADC). Opciones:
  - Poner `GOOGLE_API_KEY` en `chat/.env` para usar la ruta por API key (el servidor fue actualizado para intentar la llamada REST con la key si existe).
  - O configurar ADC exportando `GOOGLE_APPLICATION_CREDENTIALS` apuntando al JSON de la service account.
- Problemas con embeddings o Chroma: revisa la carpeta `./data/chroma` para ver si los índices fueron persistidos tras subir documentos.
- Si ves errores de import (por ejemplo ` uvicorn` o `requests`), instala dependencias:
```bash
pip install -r requirements.txt
pip install "uvicorn[standard]" requests python-multipart
```

6) Notas de diseño
- **Opción 1 (un documento por índice):** Llamar `/documents/upload` genera un nuevo `document_id` con su propio índice. Útil si quieres chatear sobre documentos por separado.
- **Opción 2 (múltiples documentos en un índice):** Llamar `/documents/upload` una vez y luego usar `/documents/append` para adjuntar más PDFs al mismo `document_id`. Útil si quieres que el chat busque en todos los documentos combinados.
- Cada llamada a `/chat` busca los `k=4` chunks más similares en el índice del `document_id` especificado.
- La conversación (historial) es persistida en MongoDB por `user_id` + `document_id`, así que si usas `append`, el historial se mantiene unificado.

Archivo relacionado: [docs/chat-requests.md](docs/chat-requests.md)


# Primer PDF
curl -X POST "http://127.0.0.1:8000/documents/upload?user_id=usuario1" \
  -F "file=@./ley_organica_de_proteccion_de_datos_personales.pdf"
# Respuesta: {"document_id": "abc-123", "chunks": 10}

# Segundo PDF al mismo índice
curl -X POST "http://127.0.0.1:8000/documents/append?user_id=usuario1&document_id=7df7579e-4c7d-4254-a887-44f8f451976f" \
  -F "file=@./dley_organica_del_consumidor.pdf"
# Respuesta: {"document_id": "abc-123", "appended_chunks": 12}
