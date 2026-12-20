# Local HTTPS certificates

Before running Docker Compose, follow the [HTTPS setup in the project README](../../README.md#reverse-proxy-and-https-setup). Run the command for your shell from the repository root. It creates a self-signed certificate with `localhost` in the Subject Alternative Name (SAN); a browser trust warning is still expected for this local setup.

The generated `localhost.key` and `localhost.crt` files are ignored by Git.
