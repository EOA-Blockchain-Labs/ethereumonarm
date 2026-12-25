Ethlambda
===================

This package provides Ethlambda, a minimalist Ethereum consensus client written in Rust by LambdaClass, packaged for Ethereum on ARM.

Services
--------

This package installs systemd services for running the beacon node and validator client on Mainnet, Hoodi and Sepolia. The services are disabled by default.

- ``ethlambda-beacon.service``: The beacon node service (Mainnet).
- ``ethlambda-validator.service``: The validator client service (Mainnet).
- ``ethlambda-beacon-hoodi.service`` / ``ethlambda-validator-hoodi.service``: Hoodi testnet.
- ``ethlambda-beacon-sepolia.service`` / ``ethlambda-validator-sepolia.service``: Sepolia testnet.
- ``*-mev.service`` variants of each service use a builder (MEV-Boost / Commit-Boost) on ``http://127.0.0.1:18550``.

To start the Mainnet beacon node, run:

.. code-block:: bash

   sudo systemctl enable --now ethlambda-beacon.service

Configuration
-------------

Configuration arguments are defined in the environment files located in ``/etc/ethereum/``.

- ``/etc/ethereum/ethlambda-beacon.conf``: Configuration for the beacon node.
- ``/etc/ethereum/ethlambda-validator.conf``: Configuration for the validator client.

You can edit these files to customize the arguments passed to the Ethlambda binary.

The beacon services announce the node's public IP for peer discovery (``--discovery.advertise-ip``).
By default it is detected at each start with ``curl -4 https://ifconfig.me``. To set it yourself,
fill in ``ADVERTISE_IP`` in the beacon config file; do not add ``--discovery.advertise-ip`` to ``ARGS``.

Before starting a validator, set ``--suggested-fee-recipient`` and put your keystores in
``/home/ethereum/.ethlambda-validator/validators`` and one password file per keystore in
``/home/ethereum/.ethlambda-validator/secrets``. For brand-new keys with no signing history,
add ``--init-slashing-protection`` for the first start only.

Ports
-----

- ``9000/UDP``: discovery (discv5)
- ``9001/TCP+UDP``: libp2p gossip
- ``5052/TCP``: Beacon API (localhost)
- ``5054/TCP``: Prometheus metrics (localhost)

Open ports 9000 and 9001 in your router/firewall.

Data Directories
----------------

By default, this package stores data in the ``ethereum`` user's home directory:

- ``/home/ethereum/.ethlambda`` (``.ethlambda-hoodi``, ``.ethlambda-sepolia`` for testnets)
- ``/home/ethereum/.ethlambda-validator``

User and Group
--------------

The services run as the ``ethereum`` user and group.

Package Details
---------------

- **Maintainer**: Ethereum on ARM <info@ethereumonarm.com>
- **Upstream URL**: https://github.com/lambdaclass/ethlambda
