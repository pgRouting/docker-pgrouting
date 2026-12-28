FROM pgrouting/pgrouting:18-3.7-develop

ENV OSM2PGROUTING_VERSION=3.0.1

# libpqxx-dev is pinned to the series of the runtime library installed below.
# Otherwise a newer libpqxx-dev would link osm2pgrouting to a runtime library
# that the autoremove at the end of the build deletes.

RUN apt update \
 && apt install -y \
        libpqxx-8.0 \
 && apt install -y \
        build-essential \
        cmake \
        wget \
        libboost-program-options-dev \
        libexpat1 \
        libexpat-dev \
        libosmium2-dev \
        libpqxx-dev=8.0.* \
        zlib1g-dev \
 && cd /usr/local/src \
 && wget https://github.com/pgRouting/osm2pgrouting/archive/v${OSM2PGROUTING_VERSION}.tar.gz \
 && tar xvf v${OSM2PGROUTING_VERSION}.tar.gz \
 && cd osm2pgrouting-${OSM2PGROUTING_VERSION} \
 && mkdir build \
 && cd build \
 && cmake .. \
 && make \
 && make install \
#  && cd ../tools/osmium/ \
#  && mkdir build \
#  && cd build \
#  && cmake .. \
#  && make \
#  && make install \
 && cd /usr/local/src \
 && rm -rf ./* \
 && apt purge -y --autoremove \
        build-essential \
        cmake \
        wget \
        libboost-program-options-dev \
        libexpat-dev \
        libosmium2-dev \
        libpqxx-dev \
        zlib1g-dev \
 && apt autoremove -y \
 && rm -rf /var/lib/apt/lists/*
