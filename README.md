# Smart Vault R0 Dashboard (React prototype)

A frontend demonstration based on Vault-R0-FSD-extract.pdf. **All readings and controls are simulated.** No ESP32, MQTT broker, signing verification, backend, database, or production security is implemented.

## Run locally

Install Node.js 20.19+ or 22.12+ and npm. In this folder:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Build for static hosting

```bash
npm run build
```

Deploy the generated `dist/` directory to a static hosting service such as Vercel, Netlify, or S3/CloudFront. Hosting is not included in this download.

## Future real-data integration

ESP32-S3 -> MQTT broker -> trusted backend (verify ATECC608C signatures, timestamps, sequence numbers, seal state) -> authenticated HTTPS/WebSocket API -> React dashboard.

Do not put signing keys or broker administrator credentials in frontend code. A real certificate must be issued by the trusted backend after verification, not by this demo print function.
