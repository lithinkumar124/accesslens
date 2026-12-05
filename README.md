# AccessLens

Assistive OCR, object detection and speech.

[Launch public demo](https://pulla-lithin-kumar-ai.sparklingcucumber.chatgpt.site/projects/accesslens/) · [Portfolio](https://pulla-lithin-kumar-ai.sparklingcucumber.chatgpt.site/)

## Working pipeline

Tesseract.js runs OCR in its worker, producing recognized words, text and model confidence. COCO-SSD is a separate optional object detection task with annotated boxes; it is not a generative scene description. The browser SpeechSynthesis API reads the result at the selected rate. Voice availability depends on the device. Reports can be exported and saved without the original image.

The station sign is generated on canvas, then passed to the actual OCR model. Text is not filled from a sample answer. Uploads support JPEG, PNG and WebP with size limits.

## What to explain in an interview

Explain OCR segmentation versus object detection, why OCR confidence is not calibrated accuracy, and how local processing changes privacy and memory requirements. Explain lazy-loading model dependencies, explicit loading/error states, speech cancellation and escaping OCR text before rendering HTML.

This is an assistive reading prototype, not obstacle avoidance or independent navigation. It can omit words, misread critical text and miss objects outside COCO's classes. It does not diagnose disability or claim user-study validation.

## Evaluation plan

Measure character/word error rate on consented printed signs with varied blur, rotation and illumination; measure detection precision/recall by object class. Test keyboard use and screen readers with users, and check speech intelligibility. Compare preprocessing approaches without leaking test examples into tuning. Future work: language selection, perspective rectification, document layout reading and explicit image quality feedback.


## Architecture and persistence

- dist/index.html selects this app; dist/products.js contains a shared studio runtime with lazy model loading.
- dist/product-core.js contains pure geometry/detection/routing algorithms.
- worker/router.mjs serves the API and fixed model resource; server.cjs adapts it to Node HTTP and SQLite.
- drizzle/0000_experiments.sql creates the schema; tests/ covers algorithm edge cases and browser workspace isolation.

Run Node.js 24+ with `npm start` (http://127.0.0.1:4173), then `npm test`. No paid keys or npm install are required; first-use inference needs internet access to the pinned runtime/model sources. Only RoadWatch requests the ONNX model proxy.

SQLite is created in ignored data/ and survives local server restarts. Hosted demos use the portfolio's D1 database and the same API. A random browser key partitions saved records; it is a demo capability, not a signed-in user account. Do not save confidential data. GitHub hosts source code, not a running database. A deployment needs persistent storage, HTTPS and abuse controls before broader production use.

API: GET /api/health; GET/POST /api/projects/accesslens/experiments; GET /api/projects/accesslens/experiments/:id. Requests require X-Workspace-Key (browser UUID). SQL is parameterized; writes validate body size, JSON and origin. There is a 25-record-per-workspace/project retention cap.

## Honest project scope

Built for Pulla Lithin Kumar with AI-assisted development. Upstream model training and library work are explicitly credited in THIRD_PARTY_NOTICES.md. Learn the pipeline, modify it, gather evaluation evidence and explain the tradeoffs; do not claim pretrained models or upstream research as independently authored work. These repositories do not claim acceptance by any employer or guaranteed recruitment outcomes.


Source license: AGPL-3.0. Personal photographs/identity assets are excluded from reuse. Full upstream notices and licenses are included.
