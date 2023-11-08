## Copy baserom(s) for asset extraction

For each version (jp/us/eu) that you want to build an executable for, put an existing ROM at
`./baserom.<version>.z64` for asset extraction.

## Install build dependencies

This build system requires Docker. Ensure that you have Docker installed on your system before proceeding.

## Build the Docker image

```
docker build -t sm64ex .
```

## Build the executable.

Run the following command to build. To turn certain features on and off, append any needed [build flags](https://github.com/sm64pc/sm64pc/wiki/Build-options) to your `make` invocation like so:

```
docker run --rm -v ${PWD}:/sm64ex sm64ex make BETTERCAMERA=1 EXTERNAL_DATA=1 -j4
```