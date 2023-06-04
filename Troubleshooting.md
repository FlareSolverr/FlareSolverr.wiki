# Follow these steps if you're having issues with FlareSolverr

**These can be reversed after testing if they're found not to be related to your issues.**

***

* Follow our [README](https://github.com/FlareSolverr/FlareSolverr/blob/master/README.md) for how to install, configure, and use FlareSolverr.

* FlareSolverr should be running on the same device and using the same IP as is making the requests.

* Disable/remove any `proxy` or `VPN` for FlareSolverr and the source of the requests (e.g. Jackett).

* Disable `IPv6` for the host, or all relevant containers (e.g. FlareSolverr and Jackett) if using Docker.

* If using Docker, make sure all relevant containers are on the `host` network.

* If using FlareSolverr with Jackett or Prowlarr, add the public indexer `TorrentQQ` and run a test search; you should see the request processed by FlareSolverr. If there's no request to FlareSolverr, ensure you have configured FlareSolverr correctly in [Jackett](https://github.com/Jackett/Jackett/wiki/Troubleshooting#error-connecting-to-flaresolverr-server) or [Prowlarr](https://wiki.servarr.com/prowlarr/faq#can-i-use-flaresolverr-indexers).
