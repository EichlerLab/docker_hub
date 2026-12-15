
FROM centos:7

LABEL maintainer="William T Harvey"

ARG MANTA_VERSION="1.6.0"

# CentOS 7 is EOL: point yum at vault.centos.org
RUN sed -i 's|^mirrorlist=|#mirrorlist=|g; s|^#\s*baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*.repo && \
    yum -y install tar bzip2 make gcc gcc-c++ libstdc++-static zlib-devel wget ca-certificates python && \
    yum clean all

WORKDIR /opt/

RUN wget https://github.com/Illumina/manta/releases/download/v${MANTA_VERSION}/manta-${MANTA_VERSION}.release_src.tar.bz2 && \
    tar -xjf manta-${MANTA_VERSION}.release_src.tar.bz2 && \
    mkdir build && cd build && \
    ../manta-${MANTA_VERSION}.release_src/configure --jobs=$(nproc) --prefix=/opt/manta && \
    make -j$(nproc) install && \
    cd /opt && rm -rf build manta-${MANTA_VERSION}.release_src manta-${MANTA_VERSION}.release_src.tar.bz2

ENV PATH="/opt/manta/bin:${PATH}"

WORKDIR /

RUN mkdir -p /app/ && echo -e "manta=${MANTA_VERSION}" > /app/software.list
