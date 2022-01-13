## boot script
`./boot.sh` will

pull the image and
automatically mount the the current directory to the `/root` and run the container in background.

When exiting, the container will not be stopped or deleted.
Use `./boot.sh clean` instead.