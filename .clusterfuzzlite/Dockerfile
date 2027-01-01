# ClusterFuzzLite builds the Python Atheris fuzz target in tests/ in this image.
FROM gcr.io/oss-fuzz-base/base-builder-python:ubuntu-24-04@sha256:305dcef4d002898941a92580ab0014cacecf6a6ea368abc9a9707cbf979e1c9d
COPY . /src/dot-github
WORKDIR /src/dot-github
COPY .clusterfuzzlite/build.sh /src/
