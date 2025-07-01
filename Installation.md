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

This will instantiate the Emscripten port. Open http://localhost:6931 in your browser to play the game.