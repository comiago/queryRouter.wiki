# Architecture Overview 🛠️

QueryRouter is built on a **Modular Clean Architecture**. This ensures that the parsing logic is decoupled from the server implementation.



### 🧩 Core Components
1. **The Parser (`parser.py`)**: Responsible for sanitizing the input and splitting the keyword from the query using the user-defined separator.
2. **The Router (`router.py`)**: The brain of the app. it matches keywords against the `config.yaml` and handles system shortcuts (`qr`, `dash`).
3. **The Config Loader (`config/`)**: A dynamic loader that watches for changes in the YAML file, enabling **Hot-Reload**.
4. **FastAPI Server (`server.py`)**: The entry point that handles HTTP redirects and serves the management Dashboard.

### 📡 Data Flow
`Browser Request` -> `FastAPI /search` -> `Parser` -> `Router` -> `HTTP 307 Redirect`