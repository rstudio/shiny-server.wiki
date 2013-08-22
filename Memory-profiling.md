* You can run `shiny-server` with the `--memlog` switch to instruct Shiny Server to periodically log the process's RSS, heap total, and heap used to `mem-<pid>.csv` every 2 seconds.
* To determine the open handle count of `shiny-server`, you can do ``lsof -p `pidof node` | wc -l``.
* For interactive profiling (using [node-webkit-agent](https://github.com/c4milo/node-webkit-agent)):
  * Set the environment variable `DEBUG_PORT=9999` before starting Shiny Server (or just `DEBUG_PORT=9999 shiny-server`)
  * Start node-webkit-agent by doing ``kill -SIGUSR2 `pidof node` ``
  * Navigate Google Chrome to http://c4milo.github.io/node-webkit-agent/26.0.1410.65/inspector.html?host=localhost:9999&page=0