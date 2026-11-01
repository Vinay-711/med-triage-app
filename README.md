# MedTriage — Static Build Snapshot

This repository contains a prebuilt frontend under [frontend/dist](frontend/dist). It does not contain the original application source, a package manifest or the Python backend needed to reproduce a complete development build.

## View the snapshot

```sh
python3 -m http.server 8080 --directory frontend/dist
```

Open http://localhost:8080. Static assets may depend on the original build base path; inspect the browser console if they fail to load. No dependency installation is needed just to serve these existing files.

## Continue development

The fuller source project is [med-triage-app-latest](https://github.com/Vinay-711/med-triage-app-latest). Use that repository for source changes and reproducible builds instead of editing minified bundle files here.

This is a healthcare UI demonstration, not a clinically validated diagnostic product. Use synthetic examples and do not commit patient data. No test suite or clinical evaluation is present in this snapshot.
