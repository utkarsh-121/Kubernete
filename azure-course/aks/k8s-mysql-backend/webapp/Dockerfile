# syntax=docker/dockerfile:1.4

FROM --platform=linux/amd64 python:3.10-alpine3.19 AS builder

WORKDIR /app

COPY requirements.txt .

RUN --mount=type=cache,target=/root/.cache/pip \
    apk update && \
    apk add --no-cache gcc musl-dev libffi-dev && \
    pip install --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . .

ENTRYPOINT ["python3"]
CMD ["app.py"]

FROM builder AS dev-envs

RUN apk update && \
    apk add --no-cache git

RUN addgroup -S docker && \
    adduser -S vscode -G docker

COPY --from=gloursdocker/docker:latest / /