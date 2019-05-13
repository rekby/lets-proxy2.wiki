# v0.20.2, date 2019-05-13

Initial usable version.
Features:
* http-01 and tls-alpn-01 validation
* HTTPS and HTTP reverse proxy
* Zero config for start usage
* Toml config file
* Time limit for issue certificate
* Auto include subdomains in certificate (default: domain and www.domain)
* Logging for stderr and/or file
* Self rotate log files (can disable by config)
* Can configure backend in dependence of incoming connection IP:Port
* Custom headers to backend
* Self check domain before issue cert (prevent DoS cert issue attack by requests with bad domains)
* Blacklist/whitelist of domains
* Custom port bindings