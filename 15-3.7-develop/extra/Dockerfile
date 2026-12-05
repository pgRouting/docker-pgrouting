FROM pgrouting/pgrouting:15-3.7-develop

ENV OSM2PGROUTING_VERSION=3.0.0

# libpqxx-dev is pinned to the series of the runtime library installed below.
# trixie-pgdg ships libpqxx-dev 8.x, whose headers need C++20, and osm2pgrouting
# 3.0.0 does not build against it (fixed upstream by pgRouting/osm2pgrouting#328,
# not yet released). Drop the pin once OSM2PGROUTING_VERSION includes that fix.

RUN apt update \
 && apt install -y \
        libpqxx-7.10 \
 && apt install -y \
        build-essential \
        cmake \
        wget \
        libboost-program-options-dev \
        libexpat1 \
        libexpat-dev \
        libosmium2-dev \
        libpqxx-dev=7.10.* \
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
