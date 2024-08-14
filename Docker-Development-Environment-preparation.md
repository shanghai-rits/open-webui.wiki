# Docker Development Environment preparation
There might be several issues with running things in the docker. I will tell about them on each stage you can get any.

## 1. Create `compose-dev.yaml` file (docker compose config)
Here is example config from open-webui docs:
```
name: open-webui-dev

services:
  ollama:
    volumes:
      - ollama:/root/.ollama
    container_name: ollama
    pull_policy: always
    tty: true
    restart: always
    image: ollama/ollama:${OLLAMA_DOCKER_TAG-latest}

  frontend:
    build:
      context: .
      target: build
    command: ["npm", "run", "dev"]
    depends_on:
      - backend
    extra_hosts:
      - host.docker.internal:host-gateway
    ports:
      - "3000:5173"
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package.json

  backend:
    build:
      context: .
      target: base
    command: ["bash", "dev.sh"]
    env_file: ".env"
    environment:
     - ENV=dev
     - WEBUI_AUTH=False
    volumes:
      - data:/app/backend/data
    extra_hosts:
      - host.docker.internal:host-gateway
    ports:
      - "8080:8080"
    restart: always
    develop:
      watch:
        - action: sync
          path: ./backend
          target: /app/backend
          ignore:
            - backend/data
        - action: rebuild
          path: backend/requirements.txt

volumes:
  data: {}
  ollama: {}
```
> Note: it's better hosting `ollama` yourself for many reasons - performance, RAM limit on VM(Docker on Windows), and possible problems with connecting to it even with correct config.

## 2. Define `.env`-file
Firstly note, that development docker container for backend sets `WEBUI_AUTH` to False. Otherwise you should define `WEBUI_SECRET_KEY`.

Here is example .env file that is enough to use in dev mode, and not completely enough to use it for deployment(lacks google OAuth info):
```
# Ollama URL for the backend to connect
# The path '/ollama' will be redirected to the specified backend URL
OLLAMA_BASE_URL='http://localhost:11434'

OPENAI_API_BASE_URL=''
OPENAI_API_KEY=''

# AUTOMATIC1111_BASE_URL="http://localhost:7860"

# DO NOT TRACK
SCARF_NO_ANALYTICS=true
DO_NOT_TRACK=true
ANONYMIZED_TELEMETRY=false

# WEBUI_AUTH=false # disable authentication completely, docs call it "solo mode"
ENABLE_LOGIN_FORM=false # disable login form, so only Google OAuth is available
ENABLE_OAUTH_SIGNUP=true
OAUTH_MERGE_ACCOUNTS_BY_EMAIL=true
GOOGLE_CLIENT_ID=''
GOOGLE_CLIENT_SECRET=''
# GOOGLE_OAUTH_SCOPE='openid email profile' # Default values is already like this

RAG_TOP_K=5
```
> Note: if you are using ollama externaly on your pc, you should consider using `OLLAMA_BASE_URL='http://host.docker.internal:11434'` in case of any problems.

## 3. Run docker
Use the following command:
```
docker compose -f compose-dev.yaml up --watch
```