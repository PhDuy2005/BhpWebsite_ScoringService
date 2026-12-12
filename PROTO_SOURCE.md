# Shared Proto Source

The canonical contract is `proto/scoring/v1/scoring_normal.proto` in the integration repository. In the integration checkout, the ScoringService directory and `proto/` are siblings. The generation script resolves both locations relative to its own path, so it does not require a machine-specific absolute path or a duplicate proto file in this repository.

From the integration checkout, initialize submodules and install ScoringService's Python requirements. Then run from the ScoringService directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
.\scripts\generate_grpc_stubs.ps1
```

## Current field-name mismatch

The canonical proto declares `ReadOmrPayload.student_code` as field 3 (`string`). The checked-in generated Python stub currently declares `student_uuid` at the same field number and type, and `app/grpc/service.py` constructs the payload using `student_uuid=`. The current wire representation is compatible because both are field 3 strings, but the field names have different meanings in source code and generated descriptors.

Regenerating stubs from the canonical proto alone changes the Python constructor to `student_code=`. The service code must be updated to pass the canonical name in the same change; a stub-only regeneration will leave `app/grpc/service.py` using an unsupported constructor keyword. Keep the code and stubs aligned with the shared proto when resolving this mismatch.

Do not edit or commit a second local copy of `scoring_normal.proto` to work around the discrepancy. The canonical source remains the integration repository's proto file.
