See `travis.yml` for the recipe used to test Mit on arches unsupported by Travis.

To develop Mit, it's more convenient to use a bind mount to share a git checkout between the host system (editor etc.) and Docker container, thus:

    docker build --build-arg BASE_IMAGE=i386/ubuntu --tag test - < Dockerfile
    docker run --interactive --tty --mount type=bind,source="$(pwd)",target=/work test /bin/bash
