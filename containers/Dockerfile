# Base images are pinned by digest so that a tag always gets the same layers;
# Renovate updates the digests.
FROM ghcr.io/prefix-dev/pixi:latest@sha256:ca499ee4b996de4b22d1a6a269d2093a310f9bd0a1806cc73ba1086ebc097ff6 AS build

ARG PIXI_ENV=container-services

WORKDIR /app
COPY pixi.toml pixi.lock ./

# Copy source directories needed for path-based installs
COPY .git/ .git/
COPY diracx-api/ diracx-api/
COPY diracx-cli/ diracx-cli/
COPY diracx-client/ diracx-client/
COPY diracx-core/ diracx-core/
COPY diracx-db/ diracx-db/
COPY diracx-logic/ diracx-logic/
COPY diracx-tasks/ diracx-tasks/
COPY diracx-routers/ diracx-routers/
COPY diracx-testing/ diracx-testing/
COPY pyproject.toml ./
COPY README.md ./
COPY extensions/gubbins/gubbins-api/ extensions/gubbins/gubbins-api/
COPY extensions/gubbins/gubbins-cli/ extensions/gubbins/gubbins-cli/
COPY extensions/gubbins/gubbins-client/ extensions/gubbins/gubbins-client/
COPY extensions/gubbins/gubbins-core/ extensions/gubbins/gubbins-core/
COPY extensions/gubbins/gubbins-db/ extensions/gubbins/gubbins-db/
COPY extensions/gubbins/gubbins-logic/ extensions/gubbins/gubbins-logic/
COPY extensions/gubbins/gubbins-tasks/ extensions/gubbins/gubbins-tasks/
COPY extensions/gubbins/gubbins-routers/ extensions/gubbins/gubbins-routers/
COPY extensions/gubbins/gubbins-testing/ extensions/gubbins/gubbins-testing/
COPY extensions/gubbins/pyproject.toml extensions/gubbins/
COPY extensions/gubbins/README.md extensions/gubbins/

# Switch to non-editable installs (same workaround as CI)
RUN sed -i 's@editable = true@editable = false@g' pixi.toml

RUN pixi install --frozen -e ${PIXI_ENV}

# Generate activation script
RUN pixi shell-hook -e ${PIXI_ENV} > /activate.sh

FROM ubuntu:26.04@sha256:d66b366dac61b575bee2aef07e9c26e8070096fbe84a3d4d3eb0da069b5d76db

ARG PIXI_ENV=container-services
ENV PIXI_ENV=${PIXI_ENV}

EXPOSE 8000

# Copy the installed environment
COPY --from=build /app/.pixi/envs/${PIXI_ENV} /app/.pixi/envs/${PIXI_ENV}
COPY --from=build /activate.sh /activate.sh
COPY containers/entrypoint.sh /entrypoint.sh

# In many clusters the container is run as a random uid for security reasons.
# If we mark the environment directory as group 0 and give it group write
# permissions then we're still able to manage the environment from inside the
# container.
RUN chmod -R g=u /app/.pixi

# Compatibility shim: the Helm chart invokes this micromamba entrypoint path
RUN printf '#!/bin/bash\nsource /activate.sh\nexec "$@"\n' > /usr/local/bin/_entrypoint.sh && \
    chmod +x /usr/local/bin/_entrypoint.sh

# Use tini as init (installed by pixi in the env)
ENTRYPOINT ["/bin/bash", "-c", \
            "exec /app/.pixi/envs/${PIXI_ENV}/bin/tini -- /entrypoint.sh \"$@\"", "--"]
