# Follow these steps if you're having issues with FlareSolverr

**These can be reversed after testing if they're found not to be related to your issues.**

***

* Follow our [README](https://github.com/FlareSolverr/FlareSolverr/blob/master/README.md) for how to install, configure, and use FlareSolverr.

* FlareSolverr should be running on the same device and using the same IP as the app making the request.

* If using Docker and Jackett/Prowlarr, then both FlareSolverr and Jackett/Prowlarr should be running on Docker.

* Disable/remove any `proxy` or `VPN` for FlareSolverr and the source of the requests (e.g. Jackett).

* Disable `IPv6` for the host, or if using Docker then for all relevant containers (e.g. FlareSolverr and Jackett).

* If using Docker, make sure all relevant containers are on the `host` network.

* If using FlareSolverr with Jackett or Prowlarr, add the public indexers `0Magnet`, `BT.etree` and `Torrent[CORE]`, and run a test search; you should see each request processed by FlareSolverr. If there's no request to FlareSolverr, ensure you have configured FlareSolverr correctly in [Jackett](https://github.com/Jackett/Jackett/wiki/Troubleshooting#error-connecting-to-flaresolverr-server) or [Prowlarr](https://wiki.servarr.com/prowlarr/faq#can-i-use-flaresolverr-indexers).
