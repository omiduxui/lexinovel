LEXINOVEL UPDATE PACKAGE

GitHub Pages files (upload these to the repository root, preserving icons folder):
- index.html
- manifest.webmanifest
- sw.js
- icons/ (all PNG files)

Backend files (do NOT upload these to the public GitHub Pages site):
- lexinovel-backend/worker.js
- lexinovel-backend/wrangler.toml
- lexinovel-backend/README.md

Deploy the Worker using the instructions in lexinovel-backend/README.md.
Never put OPENAI_API_KEY in GitHub or in the browser. The app asks for the Worker URL and APP_TOKEN, not the OpenAI key.
