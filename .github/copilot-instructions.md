# Copilot Instructions for contacts-app

## Project Overview
This project is a Docker-based application, but currently contains only two files:
- `docker-compose.yml` (empty)
- `secrets.txt` (contains a Postman API key)

## Key Conventions & Workflows
- **Docker Compose**: The main orchestration file is `docker-compose.yml`. As of now, it is empty. If you add services, follow standard Docker Compose v3+ syntax.
- **Secrets Management**: Sensitive information (like API keys) is stored in `secrets.txt`. Do not commit real secrets to version control. Use environment variables or Docker secrets for production.
- **Postman Integration**: The presence of a Postman API key suggests API testing or collection management may be automated. If you add scripts or workflows for this, document them here.

## Recommendations for AI Agents
- If you scaffold new services, update `docker-compose.yml` and document the service purpose and ports.
- If you add build, test, or deployment scripts, document the commands and expected outputs here.
- If you introduce new conventions (e.g., folder structure, naming), update this file with examples.
- Reference this file for project-specific instructions before making architectural changes.

## Example: Adding a Service
```yaml
services:
  contacts-db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: example
    ports:
      - "5432:5432"
```

## Next Steps
- Expand this file as the project grows.
- Remove secrets from `secrets.txt` before sharing the repo.
