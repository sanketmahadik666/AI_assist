# Multi-Model AI Receptionist System Architecture

## System Overview
A local-first, multi-model AI receptionist that processes voice input, detects intent, executes workflows, and generates responses using free open-source models. Designed for near-zero cost, low latency, and horizontal scalability.

## Core Components

### 1. Audio Input/Output Handler
- **Purpose**: Capture voice input and play back responses
- **Technology**: PyAudio for audio capture/playback
- **Integration**: Real-time streaming to STT module

### 2. Speech-to-Text (STT) Module
- **Model**: Whisper.cpp (small or base)
- **Purpose**: Convert speech to text
- **Latency Target**: <300ms
- **Fallback**: Vosk if needed

### 3. Intent Classification Module
- **Model**: DistilBERT (fine-tuned for intents)
- **Purpose**: Classify user intent from text
- **Latency Target**: <100ms
- **Alternative**: MiniLM

### 4. Response Generation Modules
- **Fast Response**: Phi-2 for simple, short responses
- **Workflow Reasoner**: Mistral 7B (Q4) for multi-step tasks
- **Deep Reasoner**: DeepSeek-R1 (distilled) for complex reasoning (rare activation)

### 5. Text-to-Speech (TTS) Module
- **Model**: Piper TTS
- **Purpose**: Convert text responses to speech
- **Alternative**: Coqui TTS

### 6. Decision Engine
- **Purpose**: Route requests based on intent and complexity
- **Logic**: Default path (Whisper -> DistilBERT -> Phi-2), conditional for workflows/ambiguity

## Data Flow Pipeline
1. Audio Input -> STT -> Text
2. Text -> Intent Classifier -> Intent Label
3. Intent -> Decision Engine -> Select Generator
4. Generator -> Response Text
5. Response Text -> TTS -> Audio Output

```mermaid
graph TD
    A[Audio Input] --> B[STT: Whisper.cpp]
    B --> C[Text]
    C --> D[Intent Classifier: DistilBERT]
    D --> E{Decision Engine}
    E -->|Simple Response| F[Phi-2]
    E -->|Multi-Step Workflow| G[Mistral 7B]
    E -->|Deep Reasoning| H[DeepSeek-R1]
    F --> I[Response Text]
    G --> I
    H --> I
    I --> J[TTS: Piper]
    J --> K[Audio Output]
```

## Model Routing Logic

### Decision Engine Flow
1. Receive transcribed text from STT
2. Classify intent using DistilBERT
3. Analyze text for complexity indicators (e.g., keywords like "schedule", "book", "explain")
4. Route based on rules:

### Routing Rules
- **Simple Responses** (greeting, acknowledgment, basic info):
  - Intent: greeting, thanks, small_talk
  - Route: Phi-2 (Fast Response)
  - Max tokens: 50

- **Multi-Step Workflows** (requests requiring steps, planning):
  - Intent: booking, scheduling, complex_query
  - Keywords: "how to", "steps for", "arrange"
  - Route: Mistral 7B (Workflow Reasoner)
  - Max tokens: 200

- **Deep Reasoning** (ambiguous, ethical, policy decisions):
  - Low intent confidence (<0.7)
  - Keywords: "should I", "is it okay", "policy"
  - Route: DeepSeek-R1 (Deep Reasoner)
  - Max tokens: 300

### Conditional Paths
- If Mistral fails or times out (>500ms), fallback to Phi-2
- DeepSeek only activated if explicitly needed, limit to 2 calls per session
- All routes include TTS output

## Model Routing Strategy
- **Default**: STT -> Intent -> Fast Response
- **Workflow Detected**: Route to Mistral 7B
- **Ambiguity/Policy**: Route to DeepSeek-R1

## Deployment Considerations
- **Local**: All models run locally via Python libraries
- **Scalability**: Containerize with Docker for horizontal scaling
- **Hardware**: CPU-first, GPU optional for larger models
- **Framework**: FastAPI for API endpoints, async processing

## Performance Targets
- Total Turn Latency: <1000ms
- STT: <300ms
- Intent: <100ms
- Response: <400ms

## Model Specifications and Integration

### Speech-to-Text
- **Primary**: Whisper.cpp (small model for speed, base for accuracy)
- **Library**: pywhispercpp or whisper-cpp-python
- **Version**: Latest stable (e.g., v1.5.4)
- **Integration**: Load model locally, process audio streams

### Intent Classification
- **Primary**: DistilBERT (fine-tuned on intent dataset)
- **Library**: transformers (Hugging Face)
- **Model ID**: distilbert-base-uncased-finetuned-sst-2-english (or custom fine-tuned)
- **Integration**: Use pipeline for text classification

### Fast Response Generation
- **Primary**: Phi-2
- **Library**: transformers
- **Model ID**: microsoft/phi-2
- **Integration**: Text generation pipeline with low max_length

### Workflow Reasoning
- **Primary**: Mistral 7B (Q4 quantized)
- **Library**: transformers with bitsandbytes or llama.cpp
- **Model ID**: mistralai/Mistral-7B-Instruct-v0.1
- **Integration**: Quantized model for CPU/GPU

### Deep Reasoning
- **Primary**: DeepSeek-R1 (distilled)
- **Library**: transformers (if available on HF)
- **Model ID**: deepseek-ai/deepseek-r1-distill-qwen-1.5b (assuming distilled version)
- **Integration**: Rare activation, full reasoning pipeline

### Text-to-Speech
- **Primary**: Piper TTS
- **Library**: piper-tts
- **Version**: Latest
- **Integration**: Generate WAV from text, play via PyAudio

### Fallbacks
- **STT**: Vosk (vosk library)
- **Intent**: MiniLM (sentence-transformers)

## Configuration Management

Configuration will be managed via a YAML file (`config.yaml`) for easy editing and version control.

### Example Configuration Structure

```yaml
models:
  stt:
    name: whisper-small
    path: ./models/whisper
    library: pywhispercpp
  intent:
    name: distilbert-base-uncased-finetuned-sst-2-english
    path: ./models/distilbert
    library: transformers
  fast_response:
    name: microsoft/phi-2
    path: ./models/phi2
    library: transformers
    max_tokens: 50
  workflow:
    name: mistralai/Mistral-7B-Instruct-v0.1
    path: ./models/mistral
    library: transformers
    quantization: q4
  deep_reasoning:
    name: deepseek-ai/deepseek-r1-distill-qwen-1.5b
    path: ./models/deepseek
    library: transformers
    max_calls: 2
  tts:
    name: en_US-lessac-medium
    path: ./models/piper
    library: piper-tts

thresholds:
  stt_latency_ms: 300
  intent_latency_ms: 100
  response_latency_ms: 400
  total_latency_ms: 1000
  intent_confidence_min: 0.7

routing_rules:
  - condition: "intent in ['greeting', 'thanks', 'small_talk']"
    route: fast_response
  - condition: "intent in ['booking', 'scheduling'] or 'steps' in text"
    route: workflow
  - condition: "confidence < 0.7 or 'policy' in text"
    route: deep_reasoning

fallbacks:
  stt: vosk
  intent: minilm
  response: phi2
```

### Configuration Loading
- Load config at startup using PyYAML
- Validate required fields
- Allow environment variable overrides for paths

## Local Deployment Setup

### Prerequisites
- Python 3.10 or higher
- Git for cloning repositories
- At least 16GB RAM (32GB recommended for Mistral/DeepSeek)
- Optional: NVIDIA GPU with CUDA for accelerated inference

### Installation Steps
1. **Clone the repository**
   ```
   git clone <repo-url>
   cd ai-receptionist
   ```

2. **Create virtual environment**
   ```
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or venv\Scripts\activate on Windows
   ```

3. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```

4. **Download models**
   ```
   python scripts/download_models.py
   ```
   This script will download and cache models locally.

5. **Configure settings**
   - Edit `config.yaml` with local paths and preferences

6. **Run the application**
   ```
   uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload
   ```


### Dependencies (requirements.txt)
```
fastapi==0.104.1
uvicorn[standard]==0.24.0
transformers==4.35.2
torch==2.1.1  # CPU version; use torch[cuda] for GPU
pywhispercpp==1.0.0
piper-tts==1.2.0
vosk==0.3.45
pyaudio==0.2.13
pyyaml==6.0.1
sentence-transformers==2.2.2  # For MiniLM fallback
bitsandbytes==0.41.2  # For quantization
```

### Directory Structure
```
ai-receptionist/
├── config.yaml
├── requirements.txt
├── scripts/
│   ├── download_models.py
│   └── setup.py
├── src/
│   ├── main.py
│   ├── modules/
│   │   ├── stt.py
│   │   ├── intent.py
│   │   ├── response.py
│   │   └── tts.py
│   └── utils/
├── models/  # Downloaded models
└── logs/
```

### Scalability Considerations
- **Horizontal Scaling**: Containerize with Docker for multiple instances
- **Load Balancing**: Use nginx or FastAPI's built-in for distributing requests
- **Model Caching**: Pre-load models in memory for faster startup
- **Resource Monitoring**: Track CPU/GPU usage and latency

## Error Handling, Fallbacks, and Performance Monitoring

### Error Handling Strategies
- **STT Module**: If transcription confidence <0.5 or timeout >300ms, switch to Vosk fallback
- **Intent Classification**: Low confidence (<0.7) triggers re-classification or routes to deep reasoning
- **Response Generation**: Model timeout (>400ms) falls back to Phi-2; OOM errors switch to CPU-only mode
- **TTS Module**: Synthesis failure returns text response with apology
- **Audio I/O**: Device errors prompt user to check microphone/speakers

### Fallback Hierarchy
1. **Primary Models**: As specified in config
2. **Secondary Models**: Listed in fallbacks section
3. **Static Responses**: Pre-defined text for critical failures
4. **Graceful Shutdown**: Log error and exit cleanly

### Performance Monitoring
- **Metrics Collection**:
  - STT latency and WER (Word Error Rate)
  - Intent accuracy and confidence scores
  - Response generation time and token count
  - TTS synthesis time
  - Total turn latency
- **Logging**: Structured logs with timestamps, levels (INFO, WARN, ERROR)
- **Threshold Alerts**: Automatic logging when metrics exceed config thresholds
- **Resource Tracking**: CPU/GPU utilization, memory usage, disk I/O
- **Health Checks**: Periodic self-tests of each module

### Recovery and Maintenance
- **Automatic Recovery**: Model reloading on persistent failures
- **User Feedback**: Allow users to report issues for model fine-tuning
- **Model Updates**: Scripted process for updating models without downtime
- **Scalability Adjustments**: Dynamic model selection based on system load

Automated Model Fine-tuning and Deployment:

Suggestion: Given that your intent classification model (DistilBERT) is fine-tuned and user feedback is mentioned for fine-tuning, you could establish an automated workflow for retraining and deploying updated models. This would involve a data collection and labeling pipeline, a scripted fine-tuning process, model versioning, and potentially A/B testing or gradual rollouts.
Benefit: This ensures the system continuously improves its accuracy and adapts to new patterns or intents with minimal manual intervention.
Comprehensive CI/CD Pipeline:

Suggestion: To support horizontal scalability and streamline deployments, implement a comprehensive Continuous Integration/Continuous Deployment (CI/CD) pipeline. This would include automated testing (unit, integration), linting, building Docker images, and automated deployment to your target environments (e.g., staging, production).
Benefit: A robust CI/CD pipeline reduces manual errors, accelerates the release cycle, and maintains consistency across all deployed instances of your system.
Dedicated Monitoring and Alerting Solution:

Suggestion: While performance monitoring is included, consider integrating with specialized monitoring and alerting tools. For instance, using Prometheus for collecting metrics, Grafana for creating dynamic dashboards, and Alertmanager for managing and routing alerts.
Benefit: This provides real-time, in-depth visibility into your system's health and performance, enabling proactive identification and resolution of issues through automated alerts when critical thresholds are breached.
Structured Configuration Management for Environments:

Suggestion: Beyond versioning config.yaml, establish a clear strategy for managing different configurations across development, staging, and production environments. This could involve environment-specific configuration files (e.g., config.dev.yaml, config.prod.yaml) or using environment variables more extensively for overrides.
Benefit: Prevents configuration discrepancies, simplifies environment setup, and facilitates smoother transitions between different stages of your deployment pipeline.
Container Orchestration for Scalability:

Suggestion: For managing and scaling your Docker containers, especially when deploying multiple instances horizontally, consider leveraging a container orchestration platform such as Kubernetes or Docker Swarm. These platforms automate load balancing, service discovery, scaling operations, and self-healing capabilities.
Benefit: Simplifies the operational complexity of a distributed system, enhances fault tolerance, and ensures high availability of your AI receptionist.
Gemini 2.5 Flash