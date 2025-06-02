## Docker Installation (Recommended)

The easiest way to install LDR is through Docker compose.

### Prerequisites

- [Docker](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- `cookiecutter`: Run `pip install --user cookiecutter`

### Configuring with Docker Compose

To use Docker compose, you will first need to generate a custom
compose file. In the LDR repository, run the following command
to do this interactively:

```bash
cookiecutter cookiecutter-docker/
```

This will prompt you to answer a series of questions:

- `config_name`: A unique name for this configuration.
- `build`: Whether to force Docker to build the LDR image from the current repository. Otherwise, it will download the pre-built image.
- `host_port`: The port that the LDR web interface will be exposed on.
- `host_ip`: The IP address that the LDR web server should bind to.
- `host_network`: Whether to enable host networking mode. If enabled, LDR will have access to other services running on your network. This can be useful if you already have Ollama or SearXNG running separately.
- `enable_gpu`: If true, it will enable GPU acceleration. Use this if your machine has a GPU. Disable if it does not.
- `enable_ollama`: If true, it will run an Ollama container in Docker and configure LDR to connect to it.
- `enable_searxng`: If true, it will run a SearXNG container in Docker and configure LDR to connect to it.

> **NOTE:** If you are running on an ARM machine (Mac, Nvidia Jetson, etc.), you must set `build` to true when configuring, as we currently don't have a pre-built image for ARM.

This should generate a file in the repository called `docker-compose.<config name>.yml`, where `<config name>` is whatever you entered for that parameter.

To run LDR, use the following command:

```bash
docker compose -f docker-compose.<config name>.yml up
```

**Tip:** You can run the interactive configuration process multiple times with different configuration names. This will create multiple docker files which you can use to support multiple configurations.

### Downloading Ollama Models

If you are using Ollama within Docker compose, it will be initialized by default with no models downloaded. This is not very useful! To download a model, use the following command:

```bash
docker exec local-deep-research-ollama-1 ollama pull gemma3:12b
```

This will pull the `gemma3:12b` model in ollama. After doing so, the model should be selectable in the LDR web UI.

LDR can be further configured through the web interface.

## Manual Installation

### Prerequisites

- Python 3.10 or newer
- pip (Python package manager)
- Disk space:
  - 100MB for Local Deep Research
  - 1-2GB for SearXNG
  - 5-15GB for Ollama models

### Installation Steps

1. Install Local Deep Research package:

```bash
pip install local-deep-research
```

2. Install and run SearXNG (optional but recommended):
```bash
docker pull searxng/searxng
docker run -d -p 8080:8080 --name searxng searxng/searxng
```

3. Install and set up Ollama:
```bash
# Download from https://ollama.ai
# After installation, pull your preferred model:
ollama pull gemma3:12b
```

4. Run Local Deep Research:
```bash
python -m local_deep_research.web.app
```

## Common Issues & Troubleshooting

### Ollama Connection Failures

**Issue**: Error message "Ollama connection failed" or "No language models are available"

**Solutions**:

1. **Check Ollama is running**:
   ```bash
   curl http://localhost:11434/api/tags
   ```
   If this fails, Ollama isn't running properly.

2. **Configure the correct URL** in the web interface:
   - Go to Settings > LLM tab
   - For Docker setups with custom network, set the Ollama URL to `http://ollama:11434`
   - For direct installations or host network mode, use `http://localhost:11434`

3. **Check Docker network**:
   ```bash
   docker network inspect ldr-network
   ```
   Ensure all three containers (local-deep-research, ollama, searxng) are on the same network.

4. **Verify Ollama has a model loaded**:
   ```bash
   docker exec -it ollama ollama list
   ```
   If no models are listed, pull one:
   ```bash
   docker exec -it ollama ollama pull gemma3:12b
   ```

5. **Check logs for connection errors**:
   ```bash
   docker logs local-deep-research | grep -i "ollama"
   ```

### SearXNG Issues

**Issue**: SearXNG not found or search results empty

**Solutions**:

1. **Verify SearXNG is running**:
   ```bash
   curl http://localhost:8080
   ```
   Should return the SearXNG homepage HTML.

2. **Configure the correct URL** in the web interface:
   - Go to Settings > Search Engines
   - For SearXNG, set Instance URL to `http://searxng:8080` (Docker network) or `http://localhost:8080` (direct access)

3. **Check SearXNG logs for errors**:
   ```bash
   docker logs searxng
   ```

### Web Interface Problems

**Issue**: Web interface not accessible or not responding

**Solutions**:

1. **Check if the container is running**:
   ```bash
   docker ps | grep local-deep-research
   ```

2. **Verify port configuration**:
   ```bash
   docker port local-deep-research
   ```
   Should show `5000/tcp -> 0.0.0.0:5000`

3. **Check container logs**:
   ```bash
   docker logs local-deep-research
   ```

4. **Try accessing with explicit localhost**:
   - Instead of http://127.0.0.1:5000, try http://localhost:5000
   - Or try the actual IP of your machine

5. **Verify no other services are using port 5000**:
   ```bash
   sudo lsof -i :5000  # Linux/Mac
   netstat -ano | findstr :5000  # Windows
   ```

### Torch has no CUDA

**Issue**: When using Local Document Search, an error says that Torch has no CUDA, embedding model is running on CPU, caused long indexing, even '''enable_gpu''' is set to true. This caused by cookiecutter no working properly.

**Solutions**:
1. **Edit Dockerfile:**

   add
   ```
   RUN pdm lock
   ```
   above 
   ```
   RUN pdm install --check --prod --no-editable
   ```
   This allows changes to Python dependencies managed by PDM.

2. **Edit pyproject.toml:**

   In pyproject.toml, change the url in ```[[tool.pdm.source]]```, from 
   ```
   "https://download.pytorch.org/whl/cpu"
   ```
   to
   ```
   "https://download.pytorch.org/whl/xxx"
   ```
   Where 'xxx' represents the CUDA version supported by your GPU, for example, CUDA 11.8 = cu118. It has been tested that cu118 works.

3. **Edit docker-compose default.yml:**
   in ```local-deep-research:```, add
   ```
   deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1 # alternatively, use `count: all` for all GPUs
              capabilities: [gpu]
   ```
4. **Build the Docker image:**

   The built image should now include CUDA support.

## Advanced Features

### Document Search Configuration

To set up local document search with Docker:

1. Create document directories on your host machine:
   ```bash
   mkdir -p ~/documents/research_papers
   mkdir -p ~/documents/personal_notes
   ```

2. Mount these directories to the Docker container:
   ```bash
   docker run -d -p 5000:5000 --name local-deep-research --network ldr-network \
     -v ~/documents:/docs \
     localdeepresearch/local-deep-research
   ```

3. Configure via the web interface:
   - Go to Settings > Local Collections
   - For each collection, set the path to the corresponding directory (e.g., `/docs/research_papers`)
   - Click "Reindex" to process the documents

For more information on local document search, see the [documentation](https://github.com/LearningCircuit/local-deep-research/wiki/Configuring-Local-Search).

### Using Different Models

You can use different models with Local Deep Research:

1. **Pull additional models in Ollama**:
   ```bash
   docker exec -it ollama ollama pull mistral:7b
   docker exec -it ollama ollama pull llama3:8b
   docker exec -it ollama ollama pull gemma3:12b
   ```

2. **Check available models**:
   ```bash
   docker exec -it ollama ollama list
   ```

3. **Switch models in the web interface**:
   - Go to Settings > LLM tab
   - In the "Model" dropdown, select your preferred model
   - Click "Save Settings"

Popular models for different use cases:
- For speed: `mistral:7b`
- Balanced performance: `gemma3:12b` 
- Highest quality: `llama3:70b` (requires more RAM)

### Configuring Settings Through Environment Variables

Generally, changing settings through the web interface is the easiest. However, it is also possible to configure settings through environment variables. This can be convenient for Docker compose setups where you want to standardize certain settings, like the provider or model being used.

> **_NOTE:_**  Configuring a setting via an environment variable will render it impossible to change via the web interface.

Most settings in LDR can be configured via environment variables. Below are the names of the environment variables for some common settings:

- **LDR_LLM_PROVIDER:** The model provider to use, e.g. "ollama"
- **LDR_LLM_OLLAMA_URL:** The endpoint URL to use for Ollama, e.g. "http://localhost:11434"
- **LDR_LLM_MODEL:** The name of the model to use, e.g. "gemma:12b"

> **_NOTE:_** The naming convention for environment variables is generally to capitalize the equivalent setting name, replace periods with underscores, and then prefix it with `LDR_`. So, for instance, the setting `llm.llamacpp_model_path` gets set through the `LDR_LLM_LLAMACPP_MODEL_PATH` environment variable. The setting names can be found in the [`default_settings.json`](https://github.com/LearningCircuit/local-deep-research/blob/main/src/local_deep_research/defaults/default_settings.json) file.

## Example of usage with KoboldCPP and Local Document Search

KoboldCPP can serve as a local LLM backend for this project, acting as an alternative to Ollama. This is achieved by communicating with KoboldCPP through its OpenAI-compatible API.

First, you need to obtain the API endpoint URL. KoboldCPP enables this feature by default, and the endpoint is shown in its CLI output after the service starts successfully with a model loaded. You should see something like:

  ```
  Starting OpenAI Compatible API on port 5001 at http://localhost:5001/v1/
  ```

In this case `http://localhost:5001/v1/` is the endpoint.

Now, back to this project, follow the aforementioned instruction to run cookiecutter commend. 
  ```
  cookiecutter cookiecutter-docker/
  ```

In here when it asks you `enable_ollama`, you can type 'n' and press Enter to disable it if you don't want to use Ollama.

Next, go to `docker-compose.default.yml` and modify at "ports:" like below

  ```
  ports:
      - "5000:5000"
      - "5001:5001"
  ```
This will expose port 5001 of the container. The 5001:5001 should be changed to the specific port of your API endpoint. For example, if you're using port 6000, it should be written as 6000:6000.

Then at `environment:`, add:
  ```
      - LDR_LLM_PROVIDER=OPENAI_ENDPOINT
      - LDR_LLM_OPENAI_ENDPOINT_URL=http://host.docker.internal:5001/v1/
      - OPENAI_API_KEY=your_key
      - LDR_OPENAI_API_KEY=your_key
  ```

The LDR_LLM_OPENAI_ENDPOINT_URL is modified from the endpoint url obtained before, changing from `http://localhost:5001/v1/` to `http://host.docker.internal:5001/v1/`. This makes the container communicate with the localhost API endpoint. Put the respective url instead if your endpoints is not default.

For the API key, KoboldCPP doesn't have one set by default, so you can remove the two API key environment variables mentioned above or enter a random key. If you've already set a key, replace `your_key` with the actual key you're using.

In the `volumes:` section under `local-deep-research:`, add the folder containing your documents from the host machine and map it to the container's internal storage.
   ```
   - N:\examplehostdocumentlocation\:/docrag/
   ```

The document inside host `N:\examplehostdocumentlocation\` will be mapped to `/docrag/` inside the container.

Next, follow the docker compose guide and getting the web service up and running. When started, visit `localhost:5000`  to access the project's local webpage. Navigate to `Setting` -> `LLM General` -> `LLM Provider`, you should see that the `LLM Provider` is set to "Custom OpenAI Endpoint" and the "LLM Model" is listed as `Koboldcpp/yourmodelname (Custom)`. This indicates LLM backend is now powered by KoboldCPP.

Then go to `Setting` -> `LLM Parameters`, and set `Context Window Size` to match the `Context size` in KoboldCPP.

Finally, go to `Setting` -> `Personal Notes` -> `Paths` and add the path where the documents are stored.  This path should have been mapped earlier, in this case, `/docrag/`:

   ```
   [
   "/docrag/"
   ]
   ```

Setup is complete. You can now use this project with KoboldCPP.