# Architecture and verification

The React interface manages file selection, compatibility, operation options, progress and downloads. A shared registry describes supported routes and their required dependencies. Execution planning uses that registry so that tool discovery and actual availability remain connected.

Browser processors handle formats supported by client-side libraries. The FastAPI implementation supplies format-specific native operations for local use. The Electron application combines the web interface with a packaged native engine and explicitly included processing resources.

## Verification approach

Frontend unit and component tests check planning, compatibility and interface behavior. Browser tests exercise real selection, conversion and download workflows. Python tests check parser behavior, processing options, security boundaries and generated output structure. Desktop tests cover the interface between the application and its native engine.

Output validation uses independent readers where practical. Tests inspect document members, page counts, content and operation-specific properties instead of treating a successful process exit as proof of fidelity.

## Current verification snapshot

The current build has 1,023 passing frontend unit tests. In a real browser, all 123 declared local conversion routes and all 44 declared local processing routes were exercised with real fixtures and independently validated outputs. Backend tool/security suites passed 251 tests, alongside curated API, batch-limit, migration and admin-flow suites. Live production checks covered image conversion, PDF merge, mixed Convert + Merge, partial-failure isolation, PWA manifest, security headers and accessibility.

These checks cover the tested build and local engines. They do not establish a public native processing backend, physical-device acceptance or every server route.

## Deployment boundaries

Firebase Hosting serves the public application. Browser availability is distinct from availability of a public native service. Local and desktop engines must be installed or packaged with their runtime resources. External service availability, provider access and physical-device acceptance require separate evidence.

## Further development

Useful areas for continued work include broader document-fidelity regression coverage, native engine packaging, accessible mobile interactions and verified deployment of optional server-dependent capabilities. These are development directions, not promises of currently deployed functionality.
