Openjpeg is meant to be cross platform.
If you find that your changes are not cross platform, but you want it in openjpeg, you'll have to fix that.

In this fork, I implemented `opj_merge`. A command to reference multiple jp2 files in one jpx file.
After I finished up my first draft, I got this result:
<img width="316" alt="image" src="https://github.com/dgarciabriseno/openjpeg/assets/94071409/1ee7fffd-0ee1-421b-a304-6c97c5982805">

As you might guess from this image, I was working on a Mac.


## Ubuntu
To test the "regular" build (ubuntu), I used docker.

```
docker run --rm -it -v $PWD/openjpeg:/openjpeg ubuntu:22.04 /bin/bash
```
This runs an ubuntu container. From there you can install cmake and build openjpeg.
```
apt update
apt install -y cmake
```