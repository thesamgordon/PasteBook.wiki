# `/get/{id}/content` – `GET`  
Retrieve the content of a paste by its ID.

## Query Parameters
| Parameter | Type | Required | Default Value | Description |
|-----------|------|----------|---------------|-------------|
| `compress` | `boolean` | ❌ | `true` | Whether or not to gzip-compress the response. |

## Errors  
`403 Prohibited` – User is banned.  
`404 Not Found` – No paste found with the given ID.  
`500 Internal Server Error` – Something went wrong internally.

## Success  
`200 OK` – Returns the raw or gzip-compressed paste content in plain text format.

---

# `/get/{id}/metadata` – `GET`  
Retrieve metadata about a paste, including creator info and paste settings.

## Errors  
`403 Prohibited` – User is banned.  
`404 Not Found` – Paste not found.  
`500 Internal Server Error` – Something went wrong internally.

## Success  
`200 OK` – Returns a JSON object with public metadata about the paste.
