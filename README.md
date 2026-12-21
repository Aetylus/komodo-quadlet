# Komodo Quadlet

A [Podman](https://github.com/podman-container-tools/podman) installation of [Komodo](https://komo.do/) using
[Quadlet](https://docs.podman.io/en/latest/markdown/podman-quadlet.1.html)

## Installation

1. Clone the repository:

```sh
$ git clone https://github.com/Aetylus/komodo-quadlet.git
$ cd komodo-quadlet
```

2. Create the podman secrets:

```sh
$ read -p "KOMODO_DATABASE_PASSWORD: " -s secret && printf $secret | podman secret create komodo-database-password -
$ read -p "KOMODO_JWT_SECRET: " -s secret && printf $secret | podman secret create komodo-jwt-secret -
```

3. Modify the environment files (`komodo-core.env`, `komodo-periphery.env`) for your installation.

4. Install quadlets:

```sh
$ podman quadlet install "documentdb@.container"
$ podman quadlet install --application komodo komodo/
```

5. Start `komodo-pod` service:

```sh
$ systemctl start komodo-pod
```

## Notes

* This is a proof-of-concept to assist in adding Quadlet support to Komodo. References:
    * [moghtech/komodo/issues/684](https://github.com/moghtech/komodo/issues/684)
    * [my original comment in the issue](https://github.com/moghtech/komodo/issues/684#issuecomment-7855893763)
* You may have to restart `komodo-core` for it to accept the initial periphery key
* The `.env` files are based off the `.env` files for Komodo's `compose` setup, with slight modifications to support
Quadlets
  * `komodo-core.env`: [moghtech/komodo/compose/core.env](https://raw.githubusercontent.com/moghtech/komodo/main/compose/core.env)
  * `komodo-periphery.env`: [moghtech/komodo/compose/periphery.env](https://raw.githubusercontent.com/moghtech/komodo/main/compose/periphery.env)
* While `podman quadlet install` supports downloading files from a URL, there doesn't seem to be a way to download a
  whole directory which is needed for `--application`
