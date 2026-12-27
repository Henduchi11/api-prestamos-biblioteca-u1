# API de Gestión de Préstamos y Devoluciones para Bibliotecas Universitarias

Tarea #1 - Unidad 1: Valor empresarial de las APIs  
Asignatura: **Diseño y Desarrollo de APIs** - Grupo 1 (Software)  
Estudiante: **Henry Geovanny Duchi Guazhambo**  
Universidad Politécnica Salesiana, sede Cuenca - 27 de diciembre de 2026  
Tema asignado: **07**

## Contenido

| Archivo | Descripción |
|---|---|
| [`openapi.yaml`](openapi.yaml) | Contrato OpenAPI 3.0.3 (Design-First), versión `1.0.0` |
| [`Duchi_Henry_DisDesAPIs_U1.pdf`](Duchi_Henry_DisDesAPIs_U1.pdf) | Informe (portada + 2 páginas de contenido) |
| [`Duchi_Henry_DisDesAPIs_U1.docx`](Duchi_Henry_DisDesAPIs_U1.docx) | Informe en formato editable |
| [`capturas/`](capturas/) | Contrato en Swagger Editor y validaciones |
| [`evidencias/`](evidencias/) | Salida real de la terminal de validación |
| [`.yamllint`](.yamllint) | Configuración de yamllint usada |

## Resumen del contrato

- **Recursos (6):** `/libros`, `/ejemplares`, `/lectores`, `/prestamos`, `/devoluciones`, `/reservas`. Cada uno con GET de colección (paginado), GET por id, POST, PUT y DELETE.
- **Rutas** en minúsculas, sin camelCase; parámetros en `snake_case`.
- **Errores** RFC 7807 con `application/problem+json` (`type`, `title`, `status`, `detail`, `instance`); respuestas 400, 401, 403, 404, 409 y 422.
- **Seguridad:** bearer JWT. **Servidores:** `https://api.biblioteca.example.edu.ec/v1`.
- **Privacidad:** campos sensibles marcados con `x-sensitive` y política `x-masking` (cédula, correo, teléfono, multas y referencias de pago).

## Validación

```bash
yamllint -c .yamllint openapi.yaml
npx @redocly/cli lint openapi.yaml
npx swagger-cli validate openapi.yaml
```

Resultado: los tres validadores terminan sin errores (código de salida 0).

![Swagger Editor](capturas/01-swagger-editor-contrato.png)

![Validación](capturas/03-validacion-yamllint-redocly.png)
