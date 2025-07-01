# Web port (Emscripten)

Prerequisites:

1) Docker is installed
2) A copy of the game files (mounted ISO) is present

The following command will set up the web port. Make sure to replace `/path/to/iso` with the path to the game's files:

```
docker run -p 6931:6931 \
           -v /path/to/iso:/assets \
           ghcr.io/isledecomp/isle-portable-emscripten:master
```

Open http://localhost:6931 in your browser to play the game.

Please note that this setup is primarily intended for local play. If you intend to host this publically on the Internet, be sure to set up a web server ready for production (handling SSL etc).