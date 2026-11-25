# Architecture and verification

The React interface manages file selection, compatibility, operation options, progress and downloads. A shared registry describes supported routes and their required dependencies. Execution planning uses that registry so that tool discovery and actual availability remain connected.

Browser processors handle formats supported by client-side libraries. The FastAPI implementation supplies format-specific native operations for local use. The Electron application combines the web interface with a packaged native engine and explicitly included processing resources.

## Verification approach

Frontend unit and component tests check planning, compatibility and interface behavior. Browser tests exercise real selection, conversion and download workflows. Python tests check parser behavior, processing options, security boundaries and generated output structure. Desktop tests cover the interface between the application and its native engine.

Output validation uses independent readers where practical. Tests inspect document members, page counts, content and operation-specific properties instead of treating a successful process exit as proof of fidelity.

## Deployment boundaries

Firebase Hosting serves the public application. Browser availability is distinct from availability of a public native service. Local and desktop engines must be installed or packaged with their runtime resources. External service availability, provider access and physical-device acceptance require separate evidence.

## Further development

Useful areas for continued work include broader document-fidelity regression coverage, native engine packaging, accessible mobile interactions and verified deployment of optional server-dependent capabilities. These are development directions, not promises of currently deployed functionality.
