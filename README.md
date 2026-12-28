# ResilientDB SDK

## First-time setup

Install [Poetry](https://python-poetry.org/docs/#installation) and run these commands from the repository root. Hermit downloads Python 3.10 on first use. The pinned pysha3 dependency requires Python below 3.11.

```sh
poetry env use "$PWD/bin/python3"
poetry install
```

For the local services, run `bash INSTALL.sh` on Ubuntu and activate the environment in each shell with `eval "$(poetry env activate)"`.

## Running KV service

Run the script to start 4 local nodes

`$ sh service/tools/start_kv_service_sdk.sh`

## Running Crow service (HTTP endpoints)

`$ bazel build service/http_server/crow_service_main`

`$ bazel-bin/service/http_server/crow_service_main service/tools/config/interface/client.config service/http_server/server_config.config`

For a list of endpoints visit [here](./service/http_server/README.md)

## Testing

`$ bazel-bin/service/kv_service/kv_service_tools service/tools/config/interface/service.config set test 1234`

## Running the driver

Examples of using the driver can be seen in [test_driver](/test_driver.py)

Replace the db_root_url with the address of the ResilientDB HTTP endpoints e.g. `127.0.0.1:18000`


## TODO
- Setting up linting (using [black](https://github.com/psf/black)) through github hooks
- convert the sdk into a package (for pip install)
- Potentially have a docker setup which fetched the Resdb image and runs it locally
