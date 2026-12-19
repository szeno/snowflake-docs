# Running a Worker without driver downloads

By default, a Worker on Snowpark Container Services (SPCS) downloads some source drivers each time its container starts. A Teradata Worker runs `pip install teradatasql`, which needs egress to `pypi.org` and `files.pythonhosted.org`. See [Driver download hosts by platform](../manual-migration/manual-spcs-worker-setup#driver-download-hosts-by-platform).

If your account’s network rules can’t allow those public hosts, build a custom Worker image with the driver already installed, push it to an image repository in your account, and deploy it with `scai data worker setup --custom-image`. The Worker’s external access integration then only needs to reach your source host.

This page walks through Teradata. Test the image in a non-production account first. Keep credentials out of the image and out of the build.

## How it works

The Worker image starts as root, installs the driver for its `DATA_SOURCE_TYPE`, writes the marker file `/app/.driver_installed_<source_type>`, and then runs the Worker as the unprivileged `appuser`. When the marker file already exists, the container skips the download. A custom image built `FROM` the Worker image installs the driver at build time and writes the marker itself, so the container never contacts the package host.

## Before you start

You need:

- A Linux AMD64 build machine with Docker and the [Snowflake CLI](/developer-guide/snowflake-cli/index) (`snow`). It needs access to PyPI, or a copy of the driver wheels. See [Build without PyPI access](#label-custom-worker-image-offline-build).
- SnowConvert AI CLI (`scai`) on a machine that can reach your account, with the Orchestrator already deployed. See [Deploying workers](./deploy-workers).
- An [image repository](/developer-guide/snowpark-container-services/working-with-registry-repository) that the role that pushes the image can write to, and that the role that owns the Worker service can read.
- The Worker image version to build on. Use the version your `scai` release deploys. List the available versions with:

  Copy code

  ```
  SHOW IMAGES IN IMAGE REPOSITORY snowflake.images.snowflake_images;
  ```

  Pick a `data-exchange-worker` version. Don’t use the tag `latest`.
- A `teradatasql` version approved by your organization, 17.20.0.0 or later.

Create the image repository and grant access to it:

Copy code

```
CREATE IMAGE REPOSITORY IF NOT EXISTS dmv_db.images.workers;
SHOW IMAGE REPOSITORIES IN SCHEMA dmv_db.images;   -- note repository_url

GRANT READ, WRITE ON IMAGE REPOSITORY dmv_db.images.workers TO ROLE <build_role>;
GRANT READ ON IMAGE REPOSITORY dmv_db.images.workers TO ROLE <migration_role>;
```

## Create the network objects without public hosts

Because `scai data worker setup` would otherwise create a network rule that includes the driver download hosts, create the secret, network rule, and external access integration yourself, with only the Teradata host and port. Then pass `--skip-egress` to setup so that it uses them. For the general pattern, see [Network access objects](../manual-migration/manual-spcs-worker-setup#network-access-objects).

Copy code

```
CREATE SECRET dmv_db.public.td_private_secret
  TYPE = PASSWORD
  USERNAME = '<teradata_user>'
  PASSWORD = '<teradata_password>';

CREATE NETWORK RULE dmv_db.public.td_private_egress_rule
  MODE = EGRESS
  TYPE = HOST_PORT
  VALUE_LIST = ('<teradata_host>:1025');

CREATE EXTERNAL ACCESS INTEGRATION dmv_td_private_eai
  ALLOWED_NETWORK_RULES = (dmv_db.public.td_private_egress_rule)
  ALLOWED_AUTHENTICATION_SECRETS = (dmv_db.public.td_private_secret)
  ENABLED = TRUE;

GRANT READ ON SECRET dmv_db.public.td_private_secret TO ROLE <migration_role>;
GRANT USAGE ON INTEGRATION dmv_td_private_eai TO ROLE <migration_role>;
```

The secret must be `TYPE = PASSWORD` with the Teradata login’s user name and password. The integration must list the secret in `ALLOWED_AUTHENTICATION_SECRETS`. Replace `1025` if your Teradata listener uses another port. The source system must still accept connections from Snowflake. See [Allowing SPCS to reach your source system](./deploy-workers#allowing-spcs-to-reach-your-source-system-inbound-access).

## Build the image

Log in to your account’s image registry and set the image names. `snow spcs image-registry url` returns the registry host name without `https://`.

Copy code

```
set -euo pipefail
snow spcs image-registry login
export REGISTRY="$(snow spcs image-registry url)"
export VERSION=<worker-version>                     # for example, 1.52.1
export TD_VERSION=<approved-teradatasql-version>    # 17.20.0.0 or later

export BASE="$REGISTRY/snowflake/images/snowflake_images/data-exchange-worker:$VERSION"
export IMAGE_PATH="/dmv_db/images/workers/teradata-worker:${VERSION}-td${TD_VERSION}-r1"
export IMAGE="$REGISTRY$IMAGE_PATH"
```

Create a `Dockerfile`:

Copy code

```
ARG BASE
FROM ${BASE}
ARG TD_VERSION
RUN pip install --no-cache-dir "teradatasql==${TD_VERSION}" \
 && python -c 'import teradatasql' \
 && touch /app/.driver_installed_teradata
```

The marker file `/app/.driver_installed_teradata` makes the container skip its startup download. The Worker image already starts as root and switches to `appuser` before it runs the Worker, so don’t add `USER` lines.

Build the image:

Copy code

```
docker build --platform linux/amd64 \
  --build-arg BASE="$BASE" --build-arg TD_VERSION="$TD_VERSION" \
  -t "$IMAGE" .
```

### Build without PyPI access

If the build machine can’t reach PyPI, download the driver and its dependencies on a machine that can. The wheels must match the Worker image: Python 3.11 on Linux x86\_64.

Copy code

```
pip download --only-binary=:all: \
  --platform manylinux2014_x86_64 --python-version 3.11 \
  -d wheels "teradatasql==$TD_VERSION"
```

Copy the `wheels` directory next to the `Dockerfile`, and replace its `RUN` line with:

Copy code

```
COPY wheels /tmp/wheels
RUN pip install --no-cache-dir --no-index --find-links=/tmp/wheels "teradatasql==${TD_VERSION}" \
 && rm -rf /tmp/wheels \
 && python -c 'import teradatasql' \
 && touch /app/.driver_installed_teradata
```

## Test the image offline

Both checks run with no network access and must pass:

Copy code

```
docker run --rm --network none --user appuser --entrypoint python "$IMAGE" -c 'import teradatasql'

docker run --rm --network none -e DATA_SOURCE_TYPE=teradata "$IMAGE" --help > startup.log 2>&1 || true
grep -F 'driver for teradata already installed' startup.log
if grep -qF 'Installing teradatasql' startup.log; then
  echo 'FAIL: the container tried to download the driver' >&2
  exit 1
fi
```

The first check proves that `appuser` can import the driver. The second proves that the container skips the download at startup. If the second check fails, the Worker image you built on handles the driver differently. Don’t deploy the image.

## Push the image

Copy code

```
docker push "$IMAGE"
echo "$IMAGE_PATH"
```

## Deploy the Worker

With the Orchestrator running, run setup from your AIM project. Pass the image path (without the registry host), the integration, and the secret you created:

Copy code

```
scai data worker setup \
  --connection my_snowflake \
  --compute-pool DMV_POOL \
  --source-connection my_teradata \
  --service-name TD_PRIVATE_WORKER \
  --affinity td-private \
  --custom-image "$IMAGE_PATH" \
  --skip-egress \
  --external-access-integration DMV_TD_PRIVATE_EAI \
  --source-secret DMV_DB.PUBLIC.TD_PRIVATE_SECRET
```

- `--skip-egress` makes setup use your existing objects instead of creating a network rule that includes PyPI. `--external-access-integration` and `--source-secret` name those objects, and they’re only valid together with `--skip-egress`. Without them, setup looks for the derived names listed under [`scai data worker setup`](../manual-migration/SCAI_Command_Reference#scai-data-worker-setup).
- `--skip-egress` can’t be combined with `--dcp`.
- `--affinity` routes only matching workflows to this Worker. See [Affinity](../manual-migration/data-migration-configuration-reference#affinity).
- If a Worker service with that name already exists, setup without `--yes` leaves it unchanged, so it keeps its old image. Run setup again with `--yes` to drop and re-create it with the custom image.

The role that owns the service needs `READ` on the image repository, `READ` on the secret, and `USAGE` on the integration. See [Workers on Snowpark Container Services](./required-privileges#workers-on-snowpark-container-services).

## Verify the Worker

1. Run a small migration with the Worker’s affinity, for example `affinity: td-private`, and check the row counts.
2. Restart the Worker with `scai data worker stop --service-name TD_PRIVATE_WORKER` and `scai data worker start --service-name TD_PRIVATE_WORKER`.
3. Read the container logs:

   Copy code

   ```
   SELECT SYSTEM$GET_SERVICE_LOGS('<db>.<schema>.TD_PRIVATE_WORKER', 0, 'data-exchange-worker', 500);
   ```

   Expect the line `==> ODBC driver for teradata already installed`, and no `Installing teradatasql` line.

If a check fails, stop routing workflows to this Worker until you fix the image.

## Upgrading

Rebuild the image for every `scai` release that pins a new Worker version. Set `VERSION` to the new Worker version, change the `-r1` suffix when you rebuild the same version, and repeat the build, test, and push steps. Then deploy the new image:

Copy code

```
scai data worker update --service-name TD_PRIVATE_WORKER --custom-image "$IMAGE_PATH" --yes
```

Without `--custom-image`, `scai data worker update` moves a custom image built `FROM` a pinned Worker image onto the new pinned image, reusing your layers as they were built. That isn’t a rebuild. After it, run the offline checks against the deployed image, or rebuild. See [`scai data worker update`](../manual-migration/SCAI_Command_Reference#scai-data-worker-update).

## Related content

- [Deploying workers](./deploy-workers)
- [Manual SPCS worker setup](../manual-migration/manual-spcs-worker-setup)
- [Migrating data from Teradata](./migrate-teradata)
- [Required privileges](./required-privileges)
- [Working with an image registry and repository](/developer-guide/snowpark-container-services/working-with-registry-repository)
