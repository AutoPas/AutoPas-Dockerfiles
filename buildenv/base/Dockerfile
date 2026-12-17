FROM ubuntu:24.04

ENV UBUNTUVERSION="noble" \
    DEBIAN_FRONTEND="noninteractive"

# install base requirements + stuff that makes debugging easier
RUN true \
    && apt-get -qq update \
    && apt-get -qq install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        ccache \
        cmake \
        gdb \
        git \
        gnupg \
        ninja-build \
        libsqlite3-dev \
        ssh \
        vim \
        wget \
        python3-dev \
        python3-pip \
# install AutoPas dependencies so we don't rely on bundled versions
        libeigen3-dev \
        libyaml-cpp-dev \
        libspdlog-dev \
# needed for bundled antlr4 (rule based tuning parser engine)
        uuid-dev \
    && rm -rf /var/lib/apt/lists/*

# Python packages of AutoPas' python-based tuning random forest model and its tests. Keep these in sync with
# src/autopas/tuning/tuningStrategy/pythonBasedTuning/randomForest/requirements.txt in AutoPas.
# --break-system-packages: this image has no other Python users, so a venv is unnecessary.
RUN pip install --break-system-packages --no-cache-dir \
        joblib==1.5.3 \
        numpy==2.4.2 \
        pandas==3.0.0 \
        python-dateutil==2.9.0.post0 \
        scikit-learn==1.8.0 \
        scipy==1.17.0 \
        six==1.17.0 \
        threadpoolctl==3.6.0

# If we need a newer version of cmake 
# RUN wget \
#         --no-verbose \
#         -O cmakeInstallScript.sh \
#         https://github.com/Kitware/CMake/releases/download/v3.21.0-rc3/cmake-3.21.0-rc3-linux-x86_64.sh \
#             --no-check-certificate \
#     && bash cmakeInstallScript.sh \
#             --skip-license \
#             --prefix=/usr \
#     && rm cmakeInstallScript.sh

COPY bin/entrypoint.sh /usr/local/bin
RUN ln -s /usr/local/bin/entrypoint.sh / # backwards compat
RUN mkdir -p /ccache_default_dir
RUN chmod 777 /ccache_default_dir

ENTRYPOINT ["entrypoint.sh"]
