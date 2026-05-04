# Create the API

Before we can monitor a model service, we need an API that receives requests, runs the model, and returns predictions.

This lesson uses a small FastAPI app in [service/main.py](service/main.py). The app loads a pre-trained spam classifier from `service/model.bin`, exposes a prediction route, and publishes Prometheus metrics on `/metrics`.

The model artifact is tracked in this repository because the lesson starts from a pre-trained model. There is no training notebook or script here that recreates `model.bin`, so the API and Docker image need the file to be present.

## Service workflow

```mermaid
flowchart LR
    request["GET /spam_detection_path/{message}"] --> preprocess["Clean the text"]
    preprocess --> model["Run the classifier"]
    model --> response["Return label and<br>spam probability"]
    request --> instrumentator["Prometheus<br>instrumentation"]
    instrumentator --> metrics["GET /metrics"]
```

## Key API pieces

The app creates a FastAPI instance and attaches the Prometheus instrumentator:

```python
app = FastAPI()
Instrumentator().instrument(app).expose(app)
```

`Instrumentator().instrument(app)` records request counts, request durations, response sizes, and related HTTP metrics. `expose(app)` adds the `/metrics` endpoint that Prometheus will scrape later.

The prediction route accepts the message as a path parameter:

```python
@app.get("/spam_detection_path/{message}", response_model=PredictionResponse)
async def detect_spam_path(message: str):
    return classify_message(model, message)
```

The response contains:

- `label`: the model's predicted class.
- `spam_probability`: the probability assigned to the spam class.

The service also exposes a lightweight health endpoint:

```python
@app.get("/health", response_model=HealthResponse)
def get_health():
    return HealthResponse(status="ok")
```

Health endpoints are intentionally boring. They give Docker, load balancers and operators a quick way to confirm that the API process is running before asking deeper model-specific questions.

The app uses small Pydantic response models for the root, health and prediction routes. That keeps the API contract explicit and lets FastAPI document the response schema automatically.

## Dockerfile

The Dockerfile in [service/Dockerfile](service/Dockerfile) packages the API into a reproducible container:

```dockerfile
FROM python:3.11.13-slim-bookworm

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app
COPY main.py requirements.txt model.bin /app/

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN python -m pip install --upgrade pip
RUN python -m pip install -r requirements.txt

RUN useradd --create-home --shell /usr/sbin/nologin appuser
USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "from urllib.request import urlopen; urlopen('http://127.0.0.1:8080/health', timeout=2).read()" || exit 1

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

The container listens on port `8080`. Docker Compose maps that port to your machine, so you can call the service at <http://localhost:8080>.

Three small production habits are included:

- Dependencies are installed in a virtual environment inside the image.
- The API runs as a non-root user after dependencies are installed.
- Python bytecode files are disabled in the container and logs are flushed directly to the terminal.

## Dependencies

The service dependencies live in [service/requirements.txt](service/requirements.txt). It lists the direct runtime dependencies used by the service.

## Check your understanding

After you run the stack in step `04`, try:

```bash
curl "http://localhost:8080/spam_detection_path/free%20prize%20now"
curl "http://localhost:8080/health"
curl "http://localhost:8080/metrics"
```

The first command exercises the model route. The health command checks the process. The metrics command shows what Prometheus will collect.
