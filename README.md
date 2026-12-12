# BHP Website — Scoring Service (OMR)

**English** · [Tiếng Việt](README.vi.md)

Scoring Service is a Python computer-vision service that recognizes marks from supported scanned answer sheets. It returns candidate and paper identifiers plus raw MCQ, TFQ and SAQ answers to Exam Service. Exam Service maps those answers to an exam, resolves the candidate and performs final grading; the recognition overlay does not indicate correctness or score.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Contents

- [Recognition workflow](#recognition-workflow)
- [Example output](#example-output)
- [Technology and prerequisites](#technology-and-prerequisites)
- [Run with the integration repository](#run-with-the-integration-repository)
- [Standalone development](#standalone-development)
- [Configuration and storage](#configuration-and-storage)
- [Interfaces and source layout](#interfaces-and-source-layout)
- [Limitations and evaluation](#limitations-and-evaluation)
- [Build and CI](#build-and-ci)

## Recognition workflow

1. Read an image or PDF page. PDF pages are rasterized with PyMuPDF at the implementation's configured zoom.
2. Convert to grayscale, Gaussian blur, apply Otsu inverse thresholding, and find external contours. Select four square, solid corner-marker candidates and use a perspective transform to rectify the sheet.
3. Load the coordinate templates for candidate ID, exam ID, MCQ, TFQ and SAQ. For each bubble location, measure mean grayscale in a small region; a two-cluster k-means-like threshold classifies groups as blank, selected, weakly selected, multiple-marked or ambiguous.
4. Save the rectified raw image and an annotated debug image. Return the detected identifiers and section-local raw answers.

The templates are coordinate based and correspond to the supported sheet layout; they are not a general-purpose form detector. MCQ may return multiple marked choices, TFQ emits raw statement marks, and SAQ emits digit/character marks by column. Exam Service owns mapping these raw values to question snapshots and grading them.

For PDF gRPC requests, Scoring Service processes pages in order and sends a `ReadOmrResponse` for each page, including a page-level error when processing fails. The stream can complete even when individual page responses failed. See the shared [`scoring_normal.proto`](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/proto/scoring/v1/scoring_normal.proto) contract.

## Example output

| Before recognition — scanned answer sheet | After recognition — detected marks |
| --- | --- |
| ![Original scanned answer sheet with personal identifiers masked](docs/images/omr/answer-sheet-before.png) | ![OMR output showing highlighted detected bubbles](docs/images/omr/answer-sheet-after.png) |

The published sample shows detected marks in the paper code and three answer sections. The overlay shows recognition only, not correctness or final grading. Candidate name and identification number are masked in both images. This is an illustrative example, not an accuracy benchmark.

## Technology and prerequisites

Python 3.12 · OpenCV · NumPy · PyMuPDF · FastAPI · Uvicorn · grpcio · Protocol Buffers. Python dependencies are listed in `requirements.txt`. On Linux, OpenCV runtime libraries `libgl1` and `libglib2.0-0` are installed by the Dockerfile and CI workflow. Use Python 3.12 for local parity with CI.

## Run with the integration repository

The integrated Docker Compose deployment starts the gRPC worker service and mounts shared storage for Scoring and Exam Services. It does not start the optional FastAPI application.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Set local development values in .env before starting services.
docker compose up --build -d
```

See the integration [Docker guide](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/DOCKER.md) for initialization and readiness instructions.

## Standalone development

From `ScoringService/`, create a virtual environment, install dependencies and configure a writable storage directory shared with Exam Service:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run_grpc.py
```

The gRPC server listens on `127.0.0.1:50051` by default. To run the optional REST interface separately, start `python run.py`; its Swagger UI is at `http://localhost:8082/docs` and health endpoint is `/health`.

## Configuration and storage

Set values in the process environment or IDE run configuration. Docker Compose reads the integration repository's root `.env`; standalone Python processes do not automatically load it.

| Variable | Default or guidance |
| --- | --- |
| `SCORINGSERVICE_STORAGE_ROOT_PATH` | Writable shared storage root; fallback: `EXAMSERVICE_STORAGE_ROOT_PATH`, then a development path. |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | Fallback storage root; configure the same mounted location in both services. |
| `SCORINGSERVICE_GRPC_HOST` or `GRPC_HOST` | `127.0.0.1` locally; container deployment binds to `0.0.0.0`. |
| `SCORINGSERVICE_GRPC_PORT` or `GRPC_PORT` | `50051`. |
| `APP_HOST`, `APP_PORT` | Optional REST app; default `127.0.0.1`, `8082`. |

Raw rectified pages and annotated debug images are written under `scoring-service/raw_images/` and `scoring-service/debug_images/` below the storage root. They may contain candidate or exam information; treat the storage as sensitive, restrict access, and apply an owner-approved retention policy. Do not publish real scanned sheets or logs containing identifiers.

## Interfaces and source layout

- gRPC: `ScoringNormalService.ReadOmr` server streaming, implemented in `app/grpc/`.
- Optional FastAPI: `POST /api/v1/scoring/read`, `POST /api/v1/scoring/test`, and `GET /health`, implemented in `app/api/` and `app/main.py`.
- Recognition: `app/services/answer_detection.py`.
- Coordinate templates: `app/services/coordinate_templates/`.
- Generated Python protobuf stubs: `generated/scoring/`; shared source proto is in the integration repository. The checked-in stub currently names payload field 3 `student_uuid`, while the canonical proto names it `student_code`; see [PROTO_SOURCE.md](PROTO_SOURCE.md) before regeneration because the service constructor must be updated with the stubs.

## Limitations and evaluation

Recognition depends on the supported coordinate template, visible corner markers, scan alignment, resolution, contrast and mark quality. Four-marker selection and fixed template coordinates can fail on cropped, rotated, low-contrast or differently laid out sheets. The current threshold is derived from measured bubble values on each page; blank, weak, multiple and ambiguous groups require explicit evaluation against labeled data. No accuracy, throughput or latency benchmark is claimed.

The repository currently documents no verified, de-identified, ground-truthed evaluation dataset or reproducible benchmark run. Use the [OMR evaluation plan](docs/OMR_EVALUATION.md) to prepare one before publishing metrics. Do not use student records without authorization and de-identification.

## Build and CI

```bash
python -m compileall app generated run.py run_grpc.py
```

CI runs the compile command, imports the app and templates, constructs the gRPC server, and builds the Docker image. These checks were not run for this documentation update.
