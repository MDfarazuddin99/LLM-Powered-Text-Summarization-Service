# LLM-Powered Text Summarization Service

## Overview

This project implements a production-style backend API that uses a Large Language Model (LLM) to summarize text into a structured JSON response.

The goal is to treat the LLM as a non-deterministic external dependency and build proper backend controls around it, including validation, retries, and timeouts.

---

## Goals and Non-Goals

### Goals
- Expose a clean HTTP API for text summarization
- Enforce structured, machine-readable outputs
- Handle LLM failures gracefully
- Treat prompts as versioned code
- Be easy to extend for other LLM-powered tasks

### Non-Goals
- No frontend UI
- No model training or fine-tuning
- No authentication or authorization
- No data persistence (stateless service)

---

## Technology Stack

### Required
- Language: Python 3.10+
- Framework: FastAPI
- LLM Provider: OpenAI-compatible API (OpenAI or Azure OpenAI)
- HTTP Client: httpx (async)
- Validation: Pydantic
- Configuration: Environment variables
- Server: Uvicorn

### Rationale
- FastAPI + Pydantic enforce strict API contracts
- Async I/O fits high-latency LLM calls
- Mirrors real-world backend microservices

---

## API Design

### Endpoint
POST /summarize

---

## Request Schema (Input)

{
  "text": "string",
  "max_bullets": 5,
  "tone": "neutral"
}

### Field Definitions

- text (string, required): Input text to summarize
- max_bullets (int, optional): Number of bullet points (1–10, default: 5)
- tone (string, optional): One of neutral, professional, casual

### Input Validation Rules
- text must be non-empty
- text length capped at 5,000 characters
- max_bullets must be between 1 and 10
- Invalid requests return HTTP 400

---

## Response Schema (Output)

{
  "summary": {
    "title": "Short title of the text",
    "bullets": [
      "First key point",
      "Second key point"
    ]
  },
  "metadata": {
    "model": "gpt-4o-mini",
    "tokens_used": 312,
    "latency_ms": 842
  }
}

### Output Guarantees
- Always valid JSON
- Fixed schema
- No markdown or free-form text
- Bullet count does not exceed max_bullets

---

## Prompt Design

Prompts are treated as code and must be versioned.

### Prompt Structure
- System prompt: defines behavior and output constraints
- User prompt: includes input text and parameters
- Developer prompt (optional): formatting and safety rules

### Prompt Constraints
- Output must be valid JSON
- No additional keys beyond the schema
- No explanations or commentary

---

## LLM Configuration

### Deterministic Mode (Default)
- temperature: 0
- top_p: 1.0

Used for predictable, stable API behavior.

### Creative Mode (Optional Extension)
- Enabled via explicit request flag
- Higher temperature values allowed

---

## Reliability Requirements

### Timeout Handling
- LLM request timeout: 5 seconds
- On timeout:
  - Return HTTP 504
  - Include structured error response

### Retry Strategy
- Retry on network errors and 5xx responses
- Maximum retries: 2
- Exponential backoff between attempts

### Failure Behavior
- No partial responses
- No malformed JSON returned
- All errors are explicit and typed

---

## Output Validation

All LLM responses must be validated before returning to the client.

Validation steps:
1. Parse JSON
2. Validate schema using Pydantic
3. Retry on validation failure
4. Fail fast if retries are exhausted

---

## Error Responses

Example:

{
  "error": {
    "code": "LLM_TIMEOUT",
    "message": "The summarization service timed out"
  }
}

### Error Codes
- INVALID_INPUT
- LLM_TIMEOUT
- LLM_RESPONSE_INVALID
- LLM_UNAVAILABLE

---

## Logging and Observability

Required logs:
- Request ID
- Prompt version
- Tokens used
- Request latency
- Error type (if any)

Raw user input should not be logged in production mode.

---

## Project Structure
```
app/
├── main.py
├── api/
│   └── summarize.py
├── llm/
│   ├── client.py
│   └── prompts.py
├── models/
│   ├── request.py
│   └── response.py
├── config.py
└── utils/
    └── retry.py
```
---

## Completion Criteria

This phase is complete when:
- API always returns valid structured JSON
- Invalid LLM outputs are safely handled
- Retries and timeouts are implemented
- README documents design decisions clearly

---

## Learning Outcomes

After completing this project, you should be able to explain:
- Why prompts belong in source control
- Why LLMs are non-deterministic services
- How structured output validation prevents failures
- How backend reliability patterns apply to AI systems

