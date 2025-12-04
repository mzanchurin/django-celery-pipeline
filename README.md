# django-celery-pipeline

Example of an asynchronous task processing system built with **Django** and **Celery**.  
The project demonstrates how to handle large file uploads, split them into batches, process them in the background with retries, send failed tasks to a dead-letter queue, and monitor everything via **Flower**, all wrapped in **Docker**.

---

## Goals

This repository is meant to showcase:

- Ability to work with **message queues** and **background workers**
- Designing **fault-tolerant** and **resilient** async pipelines
- Using **retries** and **dead-letter queues**
- Running a small, production-like setup with Docker

---

## Tech stack

- **Web framework:** Django
- **Task queue:** Celery
- **Broker / Result backend:** Redis or RabbitMQ
- **Monitoring:** Flower
- **Containerization:** Docker & docker-compose
- **Database:** (e.g.) PostgreSQL or SQLite (depending on config)

---

## Features

### 1. Large file upload (Django)

- Upload large files via a Django view/API endpoint
- Store file metadata and processing state in the database
- Avoid blocking the web process: all heavy work is offloaded to Celery

### 2. Batch processing pipeline (Celery)

- Split file contents into **batches** (e.g. by rows, chunks, or records)
- Create **Celery chains/groups** of tasks for batch processing
- Tasks are designed to be **idempotent**, so they can be safely retried

### 3. Retry policy

- Configurable **max retries** per task
- Exponential **backoff** between retries
- Logging of exceptions and reasons for failure

### 4. Dead-letter queue

- Dedicated **dead-letter queue** for tasks that permanently fail
- Ability to inspect failed jobs later (via broker/Flower or custom views)
- Optional manual re-run or export of dead-lettered tasks

### 5. Monitoring (Flower + Django UI)

- **Flower** for real-time monitoring of:
  - Task states
  - Queues
  - Workers
- Simple Django page to show:
  - List of jobs
  - Status of each job (pending, processing, done, failed)
  - Basic statistics for the pipeline

---

## Architecture & Components

- `web` – Django application  
  - File upload endpoint (e.g. `/upload/`)
  - Job and File models
  - Simple HTML/JSON views to display job statuses

- `worker` – Celery worker  
  - Executes tasks for:
    - File parsing
    - Batch creation
    - Batch processing
  - Implements retry policy and error logging

- `broker` – Redis or RabbitMQ  
  - Main task queues
  - Dead-letter queue (separate queue / routing key)

- `monitoring` – Flower  
  - Web UI to inspect tasks, queues, and workers

---

## Typical flow

1. User uploads a large file via the Django app.
2. Django creates a **Job** record and enqueues an initial Celery task.
3. The initial Celery task:
   - Validates the file
   - Splits it into logical batches
   - Enqueues batch-processing ta
