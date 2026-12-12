# BHP Website — Scoring Service (OMR)

**English** · [Tiếng Việt](README.vi.md)



Python computer-vision service that extracts marks and identifiers from scanned paper answer sheets. It streams page-level OMR payloads to Exam Service, which owns question mapping and final grading.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Features

- Read image or PDF answer sheets and produce structured marks.
- Use coordinate templates for candidate ID, paper ID and three answer sections.
- Return MCQ, TFQ and SAQ raw answers with section-local question numbers.
- Stream page-level successes and errors via `ScoringNormalService.ReadOmr`.
- Store raw and annotated/debug images; expose optional FastAPI endpoints for OMR and template preview.

## OMR recognition example

| Before recognition — scanned answer sheet | After recognition — detected marks |
| --- | --- |
| ![Original scanned answer sheet with personal identifiers masked](docs/images/omr/answer-sheet-before.png) | ![OMR output showing highlighted detected bubbles](docs/images/omr/answer-sheet-after.png) |

The actual recognition output highlights detected bubbles in the paper code and all three answer sections: multiple choice (MCQ), true/false (TFQ) and short answer (SAQ). The overlay visualizes detected marks, not correctness or the final score. The candidate name and identification number have been masked in both images for publication. This is an illustrative sample, not an accuracy benchmark.

## Technology stack

Python 3.12 (CI) · OpenCV · NumPy · PyMuPDF · FastAPI · Uvicorn · grpcio · Protocol Buffers

## Integrated deployment

Use the [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) repository for the complete system and shared Docker Compose configuration.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Edit development settings before running.
docker compose up --build -d
```

## Local development

Use Python 3.12 to match CI. From `ScoringService/`, create a virtual environment, install requirements and set an absolute writable storage path shared with Exam Service. The Compose deployment starts the gRPC process, not the optional REST server.

## Configuration

| Variable | Local default / guidance |
| --- | --- |
| `SCORINGSERVICE_STORAGE_ROOT_PATH` | shared writable path |
| `EXAMSERVICE_STORAGE_ROOT_PATH` | fallback storage path |
| `SCORINGSERVICE_GRPC_HOST / GRPC_HOST` | 127.0.0.1 locally |
| `SCORINGSERVICE_GRPC_PORT / GRPC_PORT` | 50051 |
| `APP_HOST / APP_PORT` | 127.0.0.1 / 8082 (optional REST) |

Set variables in the process environment or your IDE run configuration. Docker Compose reads the root `.env` file; standalone runtimes may not automatically load it.

## Local commands

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run_grpc.py
```

For the optional REST interface, run `python run.py` in a separate terminal; Swagger UI is available at `http://localhost:8082/docs`. Endpoints include `POST /api/v1/scoring/read`, `POST /api/v1/scoring/test` and `GET /health`.

## Shared contract and source layout

The [OMR proto](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/proto/scoring/v1/scoring_normal.proto) lives in the integration repository. Generated Python stubs are under `generated/scoring/`; see [PROTO_SOURCE.md](PROTO_SOURCE.md) and `scripts/generate_grpc_stubs.ps1` for regeneration. `app/services/answer_detection.py` implements detection; `app/services/coordinate_templates/` stores template coordinates; `app/grpc/` implements the streaming server and `app/api/` contains REST endpoints. Recognition depends on the supported answer-sheet templates and scan quality. No accuracy or throughput benchmark is claimed.

## Build and checks

```bash
python -m compileall app generated run.py run_grpc.py
```

These commands are configured or derived from the project build/CI setup; they have not been executed as part of this documentation draft.
