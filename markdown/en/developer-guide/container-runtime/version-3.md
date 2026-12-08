# Version 3

Snowflake Container Runtime 3 is the Latest release. New notebook services
default to this major version. To choose a runtime, see
[Using a runtime](/developer-guide/container-runtime/using-runtime).

## Code Bundle labels

Use these labels with `compute_options.runtime_version` in a Code Bundle. For
how to set a runtime, see [Using a runtime](/developer-guide/container-runtime/using-runtime).

| Hardware | Python | Label |
| --- | --- | --- |
| CPU | 3.12 | `V3-CPU-PY3.12` |
| GPU | 3.12 | `V3-GPU-PY3.12` |

Expand

Show lessSee more

## 3.1 (2026-12-03)

### System environment

- Base image: Ubuntu 24.04
- Java: OpenJDK 17
- Python: 3.12.16

### Changes

#### Added

- Added `notebook.exit(value)` to end a notebook run and return a string or JSON value. A scheduled run saves the value for its caller. An interactive session only previews it and skips the rest of that run’s cells. Cells from other runs are not affected. When the return-value feature is off, the call prints that it is not enabled and the notebook continues.
- Preinstalled `snowflake-spark-connect` 1.0.2 on the notebook runtime.
- Added the Snowflake session ID to the OpenTelemetry trace resource as `notebook.session.id`, so a notebook’s spans can be tied to its session. The tracer provider is now built at the end of session warmup instead of at extension load, and tracing starts without the attribute if the session could not be created.

#### Changed

- Upgraded `snowflake-ml-python` from 2.5.0 to 2.10.0.
- Upgraded `snowpark-connect` from 1.45.0 to 1.51.0.
- Updated `polars` from 2.0.0 to 2.1.0.
- Updated `ray` from 2.55.1 to 2.56.1.
- Removed the notebook kernel’s resource monitor, so the kernel no longer sends CPU and memory usage messages to the notebook frontend.
- Removed `nodejs-wheel-binaries`. Pyright now uses the Node.js runtime installed in the image.
- `%%sql` cells now send `--` and `/* */` comments to Snowflake instead of stripping them. Comments are visible in Query History and persist in object DDL; editing only a comment can miss the result cache. `#` comments are still removed. Comments containing `endraw` are dropped so they can’t break the Jinja `{% raw %}` wrapper. Snowflake `//` comments are not yet handled.

#### Fixed

- Fixed SQL cells with very long statements failing with `SQLParseError: Maximum number of tokens exceeded (10000)` before the query reached Snowflake. `%%sql` no longer calls `sqlparse.format()`.
- Fixed the **Stop** button not stopping a SQL cell that references a large pandas DataFrame (`{{df}}`) or a pandas DataFrame shown in the interactive DataGrid. The upload to a temporary table now runs in chunks of about 64 MB, so an interrupt takes effect within about a second instead of waiting for the whole frame to be written and uploaded. Large uploads are also faster.
- Fixed scheduled (non-interactive) notebook runs being closed mid-run by a session policy idle timeout shorter than 60 minutes. For non-interactive runs, the kernel now requests the minimum permitted connector heartbeat interval (900 seconds) instead of leaving the frequency unset, which let Snowflake apply its hourly default and close the session with error 390111.

## 3.0 (2026-10-27)

### System environment

- Base image: Ubuntu 24.04
- Java: OpenJDK 17
- Python: 3.12.15

### Changes

#### Added

- Added Iceberg table support, including Azure Data Lake Storage locations, by preinstalling `pyiceberg` with its `adlfs` integration in CPU and GPU images.
- Added `SFIcebergDataSource` to read Snowflake-managed Iceberg tables into a
  Ray Dataset via `ray.data.read_datasource`. Workers read object storage
  directly, so the read does not use a virtual warehouse. Pass a fully-qualified
  `database.schema.table` name.
- CPU and GPU images add a gated direct-Arrow display path for small pandas DataFrames. When enabled after coordinated frontend rollout, eligible frames can skip temporary-table and query-ID materialization. Larger frames and Snowpark DataFrames retain the existing path.

#### Changed

- Removed support for Python 3.10 and 3.11. This major includes Python 3.12 only.
- Upgraded `snowflake-ml-python` from 1.54.0 to 2.5.0.
- Updated `polars` from 1.44.2 to 2.0.0.

#### Fixed

- Snowflake ML log and Prometheus directories are now created even when distributed ML Runtime startup is disabled, preventing missing-path logging failures.
- ML Jobs now ignore service-instance rows that have not yet been assigned an instance ID when resolving cluster topology.

#### Notable package additions and removals

- Added `pyiceberg` 0.12.0 and `adlfs` 2026.8.0, plus the Azure identity and Blob Storage dependencies needed for Azure Iceberg table locations.
- Upgraded `polars` from 1.44.2 to 2.0.0.
- No notable top-level packages were removed.

## Package manifest

Resolved package versions for the latest release, 3.1.0. Python 3.12 only.

### Package versions: CPU

| Package | Version |
| --- | --- |
| absl-py | 2.5.1 |
| accelerate | 1.16.0 |
| adlfs | 2026.8.0 |
| aiobotocore | 3.10.0 |
| aiohappyeyeballs | 2.7.1 |
| aiohttp | 3.14.5 |
| aiohttp-cors | 0.8.1 |
| aioitertools | 0.13.0 |
| aiosignal | 1.4.0 |
| altair | 5.5.0 |
| annotated-doc | 0.0.7 |
| annotated-types | 0.8.0 |
| anyio | 4.16.0 |
| anywidget | 0.11.0 |
| appdirs | 1.4.4 |
| argon2-cffi | 25.1.0 |
| argon2-cffi-bindings | 26.2.0 |
| arrow | 1.4.0 |
| arviz | 1.3.0 |
| arviz-base | 1.3.1 |
| arviz-plots | 1.3.2 |
| arviz-stats | 1.3.3 |
| asn1crypto | 1.5.1 |
| asttokens | 3.0.2 |
| async-lru | 2.4.0 |
| attrs | 26.1.0 |
| azure-core | 1.41.0 |
| azure-identity | 1.27.0 |
| azure-storage-blob | 12.31.1 |
| babel | 2.18.0 |
| bayesian-optimization | 1.5.1 |
| beautifulsoup4 | 4.15.0 |
| better-optimize | 0.4.2 |
| bleach | 6.4.0 |
| blinker | 1.9.0 |
| boto3 | 1.43.117 |
| botocore | 1.43.117 |
| cachetools | 6.2.6 |
| causalpy | 0.8.0 |
| certifi | 2026.11.20 |
| cffi | 2.1.1 |
| charset-normalizer | 3.5.3 |
| click | 8.2.1 |
| clikit | 0.6.2 |
| cloudpickle | 3.1.2 |
| cmdstanpy | 1.3.2 |
| colorama | 0.4.6 |
| colorful | 0.5.8 |
| comm | 0.2.3 |
| contourpy | 1.4.0 |
| crashtest | 0.3.1 |
| cryptography | 50.0.2 |
| cycler | 0.12.1 |
| datasets | 5.0.1 |
| datasketches | 5.2.0 |
| debugpy | 1.8.22 |
| decorator | 5.3.2 |
| deepdiff | 8.6.2 |
| defusedxml | 0.7.1 |
| dill | 0.4.1 |
| distlib | 0.4.4 |
| evaluate | 0.4.6 |
| executing | 2.3.0 |
| fastapi | 0.165.0 |
| fastjsonschema | 2.22.3 |
| filelock | 4.3.1 |
| flaml | 2.8.0 |
| flask | 3.1.3 |
| fonttools | 4.68.0 |
| formulaic | 1.2.2 |
| fqdn | 1.6.0 |
| frozenlist | 1.8.0 |
| fsspec | 2026.6.0 |
| gcsfs | 2026.7.0 |
| geojson | 3.3.0 |
| google-api-core | 2.44.0 |
| google-auth | 2.63.1 |
| google-auth-oauthlib | 1.5.0 |
| google-cloud-core | 2.8.0 |
| google-cloud-storage | 3.17.2 |
| google-cloud-storage-control | 1.17.0 |
| google-crc32c | 1.9.0 |
| google-resumable-media | 2.11.0 |
| googleapis-common-protos | 1.76.0 |
| graphviz | 0.21 |
| grpc-google-iam-v1 | 0.14.6 |
| grpcio | 1.78.0 |
| grpcio-status | 1.78.0 |
| gunicorn | 25.0.3 |
| h11 | 0.16.0 |
| hf-xet | 1.8.0 |
| holidays | 0.109 |
| httpcore | 1.0.9 |
| httpstan | 4.17.0 |
| httpx | 0.28.1 |
| huggingface-hub | 1.16.1 |
| idna | 3.20 |
| importlib-resources | 6.5.2 |
| inflection | 0.5.1 |
| interface-meta | 2.0.1 |
| ipykernel | 7.4.0 |
| ipython | 9.19.1 |
| ipython-pygments-lexers | 1.1.1 |
| ipywidgets | 8.1.9 |
| isodate | 0.7.2 |
| isoduration | 20.11.0 |
| itsdangerous | 2.2.0 |
| jedi | 0.20.1 |
| jinja2 | 3.1.6 |
| jmespath | 1.1.0 |
| joblib | 1.6.0 |
| jpype1 | 1.7.1 |
| json5 | 0.17.3 |
| jsonpointer | 3.12 |
| jsonschema | 4.26.0 |
| jsonschema-specifications | 2025.9.1 |
| jupyter-builder | 1.3.0 |
| jupyter-client | 8.10.0 |
| jupyter-core | 5.9.1 |
| jupyter-events | 0.12.1 |
| jupyter-lsp | 2.3.1 |
| jupyter-server | 2.21.1 |
| jupyter-server-terminals | 0.5.4 |
| jupyterlab | 4.6.6 |
| jupyterlab-pygments | 0.3.0 |
| jupyterlab-server | 2.28.1 |
| jupyterlab-widgets | 3.0.17 |
| kiwisolver | 1.5.1 |
| lark | 1.3.1 |
| lazy-loader | 0.6 |
| lightgbm | 4.7.0 |
| lightgbm-ray | 0.1.9 |
| llvmlite | 0.47.0 |
| markdown-it-py | 4.3.0 |
| markupsafe | 3.0.4 |
| marshmallow | 3.26.2 |
| matplotlib | 3.11.2 |
| matplotlib-inline | 0.2.2 |
| mdurl | 0.1.2 |
| mistune | 3.4.0 |
| mlruntimes-service | 2.12.10 |
| mmh3 | 5.3.1 |
| modin | 0.37.1 |
| mpmath | 1.3.0 |
| msal | 1.39.0 |
| msal-extensions | 1.3.1 |
| msgpack | 1.2.4 |
| multidict | 7.2.1 |
| multiprocess | 0.70.19 |
| mypy-extensions | 1.2.0 |
| narwhals | 2.29.0 |
| nbclient | 0.11.0 |
| nbconvert | 7.17.2 |
| nbformat | 5.11.1 |
| nest-asyncio2 | 1.7.4 |
| networkx | 3.7 |
| nltk | 3.10.4 |
| nodeenv | 1.12.0 |
| notebook | 7.6.5 |
| notebook-shim | 0.2.4 |
| numba | 0.65.1 |
| numpy | 2.3.5 |
| nvidia-nccl-cu12 | 2.32.6 |
| oauthlib | 4.0.1 |
| opencensus | 0.11.4 |
| opencensus-context | 0.1.3 |
| openfe | 0.0.12 |
| opentelemetry-api | 1.45.2 |
| opentelemetry-exporter-otlp-common | 0.66b2 |
| opentelemetry-exporter-otlp-proto-common | 1.45.2 |
| opentelemetry-exporter-otlp-proto-grpc | 1.45.2 |
| opentelemetry-exporter-prometheus | 0.66b2 |
| opentelemetry-proto | 1.45.2 |
| opentelemetry-sdk | 1.45.2 |
| opentelemetry-semantic-conventions | 0.66b2 |
| orderly-set | 5.5.0 |
| orjson | 3.13.0 |
| packaging | 25.0 |
| pandapower | 3.5.3 |
| pandas | 2.3.3 |
| pandera | 0.26.1 |
| pandocfilters | 1.5.1 |
| parso | 0.8.7 |
| pastel | 0.2.1 |
| patsy | 1.0.3 |
| pexpect | 4.9.0 |
| pillow | 13.0.0 |
| platformdirs | 4.14.8 |
| plotly | 7.1.0 |
| polars | 2.1.0 |
| polars-runtime-32 | 2.1.0 |
| preliz | 0.27.1 |
| prometheus-client | 0.22.1 |
| prompt-toolkit | 3.0.53 |
| propcache | 0.5.4 |
| prophet | 1.5.0 |
| proto-plus | 1.29.0 |
| protobuf | 6.33.6 |
| psutil | 7.2.2 |
| psygnal | 0.17.0 |
| ptyprocess | 0.7.0 |
| pure-eval | 0.2.4 |
| py-spy | 0.4.4 |
| py4j | 0.10.9.9 |
| pyarrow | 24.0.0 |
| pyasn1 | 0.6.5 |
| pyasn1-modules | 0.4.2 |
| pycparser | 3.12 |
| pydantic | 2.14.4 |
| pydantic-core | 2.50.5 |
| pygments | 2.21.0 |
| pyiceberg | 0.12.0 |
| pyjwt | 2.15.1 |
| pylev | 1.4.0 |
| pymc | 6.2.0 |
| pymc-extras | 0.14.0 |
| pyopenssl | 26.4.0 |
| pyparsing | 3.3.3 |
| pyright | 1.1.414 |
| pyroaring | 1.2.0 |
| pystan | 3.14.0 |
| pytensor | 3.2.4 |
| pytensor-distributions | 0.2.0 |
| python-dateutil | 2.9.0.post0 |
| python-discovery | 1.9.7 |
| python-json-logger | 4.2.0 |
| pytimeparse | 1.1.10 |
| pytz | 2026.6 |
| pyyaml | 6.0.4 |
| pyzmq | 27.3.0 |
| ray | 2.56.1 |
| referencing | 0.37.0 |
| regex | 2026.11.19 |
| requests | 2.34.2 |
| requests-oauthlib | 2.0.0 |
| retrying | 1.4.2 |
| rfc3339-validator | 0.1.4 |
| rfc3986-validator | 0.1.1 |
| rfc3987-syntax | 1.1.0 |
| rich | 15.0.0 |
| rpds-py | 2026.9.1 |
| s3fs | 2026.6.0 |
| s3transfer | 0.19.3 |
| safetensors | 0.8.0 |
| scikit-learn | 1.9.1 |
| scipy | 1.15.3 |
| seaborn | 0.13.2 |
| send2trash | 2.2.0 |
| sentencepiece | 0.2.3 |
| setuptools | 84.2.1 |
| shap | 0.54.1 |
| shellingham | 1.5.4 |
| six | 1.17.0 |
| slicer | 0.0.8 |
| smart-open | 10.0.0 |
| snowflake | 1.15.0 |
| snowflake-connector-python | 4.8.1 |
| snowflake-core | 1.15.0 |
| snowflake-legacy | 1.0.4 |
| snowflake-ml-python | 2.10.0 |
| snowflake-snowpark-python | 1.55.3 |
| snowflake-spark-connect | 1.0.2 |
| snowpark-connect | 1.51.0 |
| snowpark-connect-deps-1 | 3.56.7 |
| snowpark-connect-deps-2 | 3.56.7 |
| snowpark-connect-deps-iceberg | 1.0.3 |
| sortedcontainers | 2.4.0 |
| soupsieve | 4.1.3 |
| sqlglot | 30.33.0 |
| sqlparse | 0.6.1 |
| stack-data | 0.6.3 |
| stanio | 0.5.1 |
| starlette | 1.10.0 |
| statsmodels | 0.15.0 |
| strictyaml | 1.7.3 |
| sympy | 1.14.0 |
| tenacity | 9.2.1 |
| terminado | 0.18.1 |
| threadpoolctl | 3.8.0 |
| tinycss2 | 1.5.1 |
| tokenizers | 0.23.3 |
| tomlkit | 0.15.2 |
| torch | 2.13.0+cpu |
| torchvision | 0.28.0+cpu |
| tornado | 6.6.1 |
| tqdm | 4.70.1 |
| traitlets | 5.16.1 |
| transformers | 5.17.0 |
| typeguard | 4.6.1 |
| typer | 0.29.2 |
| typing-extensions | 4.16.0 |
| typing-inspect | 0.9.0 |
| typing-inspection | 0.4.5 |
| tzdata | 2026.6 |
| tzlocal | 5.4.5 |
| uri-template | 1.3.0 |
| urllib3 | 2.8.0 |
| uvicorn | 0.54.0 |
| virtualenv | 21.14.5 |
| wcwidth | 0.9.5 |
| webargs | 8.7.1 |
| webcolors | 25.10.0 |
| webencodings | 0.6.1 |
| websocket-client | 1.9.2 |
| werkzeug | 3.1.9 |
| wheel | 0.48.0 |
| widgetsnbextension | 4.0.16 |
| wrapt | 2.5.2 |
| xarray | 2026.9.0 |
| xarray-einstats | 0.11.0 |
| xgboost | 3.3.0 |
| xgboost-ray | 0.1.19 |
| xxhash | 4.1.0 |
| yarl | 1.25.1 |
| zstandard | 0.25.0 |

Expand

Show lessSee more

### Package versions: GPU

| Package | Version |
| --- | --- |
| absl-py | 2.5.1 |
| accelerate | 1.16.0 |
| adlfs | 2026.8.0 |
| aiobotocore | 3.10.0 |
| aiohappyeyeballs | 2.7.1 |
| aiohttp | 3.14.5 |
| aiohttp-cors | 0.8.1 |
| aioitertools | 0.13.0 |
| aiosignal | 1.4.0 |
| altair | 5.5.0 |
| annotated-doc | 0.0.7 |
| annotated-types | 0.8.0 |
| anyio | 4.16.0 |
| anywidget | 0.11.0 |
| appdirs | 1.4.4 |
| argon2-cffi | 25.1.0 |
| argon2-cffi-bindings | 26.2.0 |
| arrow | 1.4.0 |
| arviz | 1.3.0 |
| arviz-base | 1.3.1 |
| arviz-plots | 1.3.2 |
| arviz-stats | 1.3.3 |
| asn1crypto | 1.5.1 |
| asttokens | 3.0.2 |
| async-lru | 2.4.0 |
| attrs | 26.1.0 |
| azure-core | 1.41.0 |
| azure-identity | 1.27.0 |
| azure-storage-blob | 12.31.1 |
| babel | 2.18.0 |
| bayesian-optimization | 1.5.1 |
| beautifulsoup4 | 4.15.0 |
| better-optimize | 0.4.2 |
| bleach | 6.4.0 |
| blinker | 1.9.0 |
| boto3 | 1.43.117 |
| botocore | 1.43.117 |
| cachetools | 6.2.6 |
| causalpy | 0.8.0 |
| certifi | 2026.11.20 |
| cffi | 2.1.1 |
| charset-normalizer | 3.5.3 |
| click | 8.2.1 |
| clikit | 0.6.2 |
| cloudpickle | 3.1.2 |
| cmdstanpy | 1.3.2 |
| colorama | 0.4.6 |
| colorful | 0.5.8 |
| comm | 0.2.3 |
| contourpy | 1.4.0 |
| crashtest | 0.3.1 |
| cryptography | 50.0.2 |
| cuda-bindings | 12.9.11 |
| cuda-core | 0.7.0 |
| cuda-pathfinder | 1.9.1 |
| cuda-python | 12.9.11 |
| cuda-toolkit | 12.9.1 |
| cudf-cu12 | 26.2.1 |
| cuml-cu12 | 26.2.0 |
| cupy-cuda12x | 14.2.0 |
| cycler | 0.12.1 |
| datasets | 5.0.1 |
| datasketches | 5.2.0 |
| debugpy | 1.8.22 |
| decorator | 5.3.2 |
| deepdiff | 8.6.2 |
| defusedxml | 0.7.1 |
| dill | 0.4.1 |
| distlib | 0.4.4 |
| evaluate | 0.4.6 |
| executing | 2.3.0 |
| faiss-gpu-cu12 | 1.14.1.post1 |
| fastapi | 0.165.0 |
| fastjsonschema | 2.22.3 |
| filelock | 4.3.1 |
| flaml | 2.8.0 |
| flask | 3.1.3 |
| fonttools | 4.68.0 |
| formulaic | 1.2.2 |
| fqdn | 1.6.0 |
| frozenlist | 1.8.0 |
| fsspec | 2026.6.0 |
| gcsfs | 2026.7.0 |
| geojson | 3.3.0 |
| google-api-core | 2.44.0 |
| google-auth | 2.63.1 |
| google-auth-oauthlib | 1.5.0 |
| google-cloud-core | 2.8.0 |
| google-cloud-storage | 3.17.2 |
| google-cloud-storage-control | 1.17.0 |
| google-crc32c | 1.9.0 |
| google-resumable-media | 2.11.0 |
| googleapis-common-protos | 1.76.0 |
| graphviz | 0.21 |
| grpc-google-iam-v1 | 0.14.6 |
| grpcio | 1.78.0 |
| grpcio-status | 1.78.0 |
| gunicorn | 25.0.3 |
| h11 | 0.16.0 |
| hf-xet | 1.8.0 |
| holidays | 0.109 |
| httpcore | 1.0.9 |
| httpstan | 4.17.0 |
| httpx | 0.28.1 |
| huggingface-hub | 1.16.1 |
| idna | 3.20 |
| importlib-resources | 6.5.2 |
| inflection | 0.5.1 |
| interface-meta | 2.0.1 |
| ipykernel | 7.4.0 |
| ipython | 9.19.1 |
| ipython-pygments-lexers | 1.1.1 |
| ipywidgets | 8.1.9 |
| isodate | 0.7.2 |
| isoduration | 20.11.0 |
| itsdangerous | 2.2.0 |
| jedi | 0.20.1 |
| jinja2 | 3.1.6 |
| jmespath | 1.1.0 |
| joblib | 1.6.0 |
| jpype1 | 1.7.1 |
| json5 | 0.17.3 |
| jsonpointer | 3.12 |
| jsonschema | 4.26.0 |
| jsonschema-specifications | 2025.9.1 |
| jupyter-builder | 1.3.0 |
| jupyter-client | 8.10.0 |
| jupyter-core | 5.9.1 |
| jupyter-events | 0.12.1 |
| jupyter-lsp | 2.3.1 |
| jupyter-server | 2.21.1 |
| jupyter-server-terminals | 0.5.4 |
| jupyterlab | 4.6.6 |
| jupyterlab-pygments | 0.3.0 |
| jupyterlab-server | 2.28.1 |
| jupyterlab-widgets | 3.0.17 |
| kiwisolver | 1.5.1 |
| lark | 1.3.1 |
| lazy-loader | 0.6 |
| libcudf-cu12 | 26.2.1 |
| libcuml-cu12 | 26.2.0 |
| libkvikio-cu12 | 26.2.0 |
| libraft-cu12 | 26.2.0 |
| librmm-cu12 | 26.2.0 |
| lightgbm | 4.7.0 |
| lightgbm-ray | 0.1.9 |
| llvmlite | 0.44.0 |
| markdown-it-py | 4.3.0 |
| markupsafe | 3.0.4 |
| marshmallow | 3.26.2 |
| matplotlib | 3.11.2 |
| matplotlib-inline | 0.2.2 |
| mdurl | 0.1.2 |
| mistune | 3.4.0 |
| mlruntimes-service | 2.12.10 |
| mmh3 | 5.3.1 |
| modin | 0.37.1 |
| mpmath | 1.3.0 |
| msal | 1.39.0 |
| msal-extensions | 1.3.1 |
| msgpack | 1.2.4 |
| multidict | 7.2.1 |
| multiprocess | 0.70.19 |
| mypy-extensions | 1.2.0 |
| narwhals | 2.29.0 |
| nbclient | 0.11.0 |
| nbconvert | 7.17.2 |
| nbformat | 5.11.1 |
| nest-asyncio2 | 1.7.4 |
| networkx | 3.7 |
| nltk | 3.10.4 |
| nodeenv | 1.12.0 |
| notebook | 7.6.5 |
| notebook-shim | 0.2.4 |
| numba | 0.61.2 |
| numba-cuda | 0.22.2 |
| numpy | 2.2.6 |
| nvidia-cublas-cu12 | 12.9.1.4 |
| nvidia-cuda-cccl-cu12 | 12.9.27 |
| nvidia-cuda-cupti-cu12 | 12.9.79 |
| nvidia-cuda-nvcc-cu12 | 12.9.86 |
| nvidia-cuda-nvrtc-cu12 | 12.9.86 |
| nvidia-cuda-runtime-cu12 | 12.9.79 |
| nvidia-cudnn-cu12 | 9.20.0.48 |
| nvidia-cufft-cu12 | 11.4.1.4 |
| nvidia-cufile-cu12 | 1.14.1.1 |
| nvidia-curand-cu12 | 10.3.10.19 |
| nvidia-cusolver-cu12 | 11.7.5.82 |
| nvidia-cusparse-cu12 | 12.5.10.65 |
| nvidia-cusparselt-cu12 | 0.8.1 |
| nvidia-libnvcomp-cu12 | 5.1.0.21 |
| nvidia-ml-py | 13.615.71 |
| nvidia-nccl-cu12 | 2.29.7 |
| nvidia-nvjitlink-cu12 | 12.9.86 |
| nvidia-nvshmem-cu12 | 3.4.5 |
| nvidia-nvtx-cu12 | 12.9.79 |
| nvtx | 0.2.17 |
| oauthlib | 4.0.1 |
| opencensus | 0.11.4 |
| opencensus-context | 0.1.3 |
| openfe | 0.0.12 |
| opentelemetry-api | 1.45.2 |
| opentelemetry-exporter-otlp-common | 0.66b2 |
| opentelemetry-exporter-otlp-proto-common | 1.45.2 |
| opentelemetry-exporter-otlp-proto-grpc | 1.45.2 |
| opentelemetry-exporter-prometheus | 0.66b2 |
| opentelemetry-proto | 1.45.2 |
| opentelemetry-sdk | 1.45.2 |
| opentelemetry-semantic-conventions | 0.66b2 |
| orderly-set | 5.5.0 |
| orjson | 3.13.0 |
| packaging | 25.0 |
| pandapower | 3.5.3 |
| pandas | 2.3.3 |
| pandera | 0.26.1 |
| pandocfilters | 1.5.1 |
| parso | 0.8.7 |
| pastel | 0.2.1 |
| patsy | 1.0.3 |
| peft | 0.17.1 |
| pexpect | 4.9.0 |
| pillow | 13.0.0 |
| platformdirs | 4.14.8 |
| plotly | 7.1.0 |
| polars | 2.1.0 |
| polars-runtime-32 | 2.1.0 |
| preliz | 0.22.0 |
| prometheus-client | 0.22.1 |
| prompt-toolkit | 3.0.53 |
| propcache | 0.5.4 |
| prophet | 1.5.0 |
| proto-plus | 1.29.0 |
| protobuf | 6.33.6 |
| psutil | 7.2.2 |
| psygnal | 0.17.0 |
| ptyprocess | 0.7.0 |
| pure-eval | 0.2.4 |
| py-spy | 0.4.4 |
| py4j | 0.10.9.9 |
| pyarrow | 24.0.0 |
| pyasn1 | 0.6.5 |
| pyasn1-modules | 0.4.2 |
| pycparser | 3.12 |
| pydantic | 2.14.4 |
| pydantic-core | 2.50.5 |
| pygments | 2.21.0 |
| pyiceberg | 0.12.0 |
| pyjwt | 2.15.1 |
| pylev | 1.4.0 |
| pylibcudf-cu12 | 26.2.1 |
| pylibraft-cu12 | 26.2.0 |
| pymc | 6.2.0 |
| pymc-extras | 0.10.0 |
| pyopenssl | 26.4.0 |
| pyparsing | 3.3.3 |
| pyright | 1.1.414 |
| pyroaring | 1.2.0 |
| pystan | 3.14.0 |
| pytensor | 3.2.4 |
| python-dateutil | 2.9.0.post0 |
| python-discovery | 1.9.7 |
| python-json-logger | 4.2.0 |
| pytimeparse | 1.1.10 |
| pytz | 2026.6 |
| pyyaml | 6.0.4 |
| pyzmq | 27.3.0 |
| rapids-logger | 0.2.3 |
| ray | 2.56.1 |
| referencing | 0.37.0 |
| regex | 2026.11.19 |
| requests | 2.34.2 |
| requests-oauthlib | 2.0.0 |
| retrying | 1.4.2 |
| rfc3339-validator | 0.1.4 |
| rfc3986-validator | 0.1.1 |
| rfc3987-syntax | 1.1.0 |
| rich | 15.0.0 |
| rmm-cu12 | 26.2.0 |
| rpds-py | 2026.9.1 |
| s3fs | 2026.6.0 |
| s3transfer | 0.19.3 |
| safetensors | 0.8.0 |
| scikit-learn | 1.9.1 |
| scipy | 1.15.3 |
| seaborn | 0.13.2 |
| send2trash | 2.2.0 |
| sentencepiece | 0.2.3 |
| setuptools | 84.2.1 |
| shap | 0.54.1 |
| shellingham | 1.5.4 |
| six | 1.17.0 |
| slicer | 0.0.8 |
| smart-open | 10.0.0 |
| snowflake | 1.15.0 |
| snowflake-connector-python | 4.8.1 |
| snowflake-core | 1.15.0 |
| snowflake-legacy | 1.0.4 |
| snowflake-ml-python | 2.10.0 |
| snowflake-snowpark-python | 1.55.3 |
| snowflake-spark-connect | 1.0.2 |
| snowpark-connect | 1.51.0 |
| snowpark-connect-deps-1 | 3.56.7 |
| snowpark-connect-deps-2 | 3.56.7 |
| snowpark-connect-deps-iceberg | 1.0.3 |
| sortedcontainers | 2.4.0 |
| soupsieve | 4.1.3 |
| sqlglot | 30.33.0 |
| sqlparse | 0.6.1 |
| stack-data | 0.6.3 |
| stanio | 0.5.1 |
| starlette | 1.10.0 |
| statsmodels | 0.15.0 |
| strictyaml | 1.7.3 |
| sympy | 1.14.0 |
| tenacity | 9.2.1 |
| terminado | 0.18.1 |
| threadpoolctl | 3.8.0 |
| tinycss2 | 1.5.1 |
| tokenizers | 0.23.3 |
| tomlkit | 0.15.2 |
| torch | 2.13.0+cu129 |
| torchvision | 0.28.0+cu129 |
| tornado | 6.6.1 |
| tqdm | 4.70.1 |
| traitlets | 5.16.1 |
| transformers | 5.17.0 |
| treelite | 4.8.1 |
| triton | 3.7.1 |
| typeguard | 4.6.1 |
| typer | 0.29.2 |
| typing-extensions | 4.16.0 |
| typing-inspect | 0.9.0 |
| typing-inspection | 0.4.5 |
| tzdata | 2026.6 |
| tzlocal | 5.4.5 |
| uri-template | 1.3.0 |
| urllib3 | 2.8.0 |
| uvicorn | 0.54.0 |
| virtualenv | 21.14.5 |
| wcwidth | 0.9.5 |
| webargs | 8.7.1 |
| webcolors | 25.10.0 |
| webencodings | 0.6.1 |
| websocket-client | 1.9.2 |
| werkzeug | 3.1.9 |
| wheel | 0.48.0 |
| widgetsnbextension | 4.0.16 |
| wrapt | 2.5.2 |
| xarray | 2026.9.0 |
| xarray-einstats | 0.11.0 |
| xgboost | 3.3.0 |
| xgboost-ray | 0.1.19 |
| xxhash | 4.1.0 |
| yarl | 1.25.1 |
| zstandard | 0.25.0 |

Expand

Show lessSee more
