# Server API

* POST requests
  
  All POST handlers expect and return JSONs that are described at the [frontend wiki](https://github.com/Satellite-GPO/gpo-webgui/wiki/Get-Signal-Data)
  * [ ] `/services/arloste` — **backwards compatibility format** to behave exact same as arloste.cpp
  * [ ] `/services/signal` — i don't know what it returns and how it calculates and what model is expected

* GET requests

  This type of requests is deprecated and is not being developed anymore. It can be toggled with `--deprecated` option
  * [x] `sim/arloste?lat={-90..90}&tmax={daily max temperature}&tmin={daily min temp}` — **backwards compatibility format** to behave exact same as arloste.cpp