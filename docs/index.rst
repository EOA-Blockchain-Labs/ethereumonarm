Ethereum on ARM
===============

**Powering Decentralization with Low-Cost, Efficient Hardware**

.. meta::
   :description lang=en: Ethereum on ARM turns ARM boards like NanoPC-T6, Rock 5B, Orange Pi 5 Plus and Raspberry Pi 5 into full Ethereum nodes with a one-command installer for Armbian. Supports Geth, Nethermind, Lighthouse, Teku, and more.

.. figure:: /_static/images/ethereum-node-light.png
   :class: only-light
   :figwidth: 90%
   :align: center
   :alt: Ethereum on ARM Devices

.. figure:: /_static/images/ethereum-node-dark.png
   :class: only-dark
   :figwidth: 90%
   :align: center
   :alt: Ethereum on ARM Devices

Welcome to the official documentation for **Ethereum on ARM**.

We provide a one-command installer that turns affordable ARM Single Board Computers (SBCs) running Armbian into full-featured Ethereum nodes.

.. tip::
   **Ready to start?**
   
   If you have a supported board, jump straight to our :doc:`Getting Started </getting-started/introduction>` guide to be up and running in minutes.

Supported Hardware
------------------

Ethereum on ARM is tested on the most powerful and efficient ARM boards available today.

.. important::
   **Recommended Boards for Full/Staking Nodes:**
   
   *   **NanoPC-T6** (16GB)
   *   **Rock 5B** (16GB)
   *   **Orange Pi 5 Plus** (16GB)
   
   *Also Supported:*
   *   **Rock 5B+ / Rock 5T** (16GB)
   *   **Orange Pi 6 Plus** (16GB)
   *   **Radxa Dragon Q8B** (16GB)
   *   **Raspberry Pi 5** (16GB + NVMe HAT, not recommended)

Documentation
-------------

Select a topic to get started:

*   :doc:`📋 TL;DR - Quick Summary </tldr>`: The basics in 5 minutes.
*   :doc:`🚀 Getting Started </getting-started/introduction>`: Step-by-step installation guide.
*   :doc:`ℹ️ Supported Hardware </overview/supported-hardware>`: List of compatible ARM boards.
*   :doc:`⚙️ Operation Guide </running-a-node/introduction>`: How to run and manage your node.
*   :doc:`📦 Packages </packages/index>`: Reference for all supported software packages.
*   :doc:`💻 Contributing </contributing/guidelines>`: Help us improve the project.

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 🚀 Getting Started

   /tldr
   /getting-started/introduction
   /getting-started/installation
   /getting-started/starting-node
   /getting-started/quickstart-cheatsheet

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: ℹ️ Overview

   /overview/about
   /overview/why-arm
   /overview/supported-hardware
   /overview/features
   /overview/architecture


.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: ⚙️ Running a Node

   /running-a-node/introduction
   /running-a-node/managing-clients
   /running-a-node/node-types
   /running-a-node/layer-1
   /running-a-node/layer-2
   /running-a-node/web3-stack
   /running-a-node/rpi5-storage
   /running-a-node/testnets

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 🔒 Staking

   /staking/index
   /staking/solo-staking
   /staking/lido
   /staking/obol-dvt-setup
   /staking/migrate-validator

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 🌐 Networks

   /networks/optimism/index
   /networks/arbitrum
   /networks/gnosis


.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 🛠️ System Utilities

   /system/index
   /system/network-vpn
   /system/backup-restore
   /system/security
   /system/troubleshooting

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: ⚡ Advanced Configuration

   /advanced/index
   /advanced/mev-boost
   /advanced/commit-boost
   /advanced/using-node-rpc
   /advanced/manual-verification

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 💻 Contributing

   /contributing/guidelines
   /contributing/building-images
   /contributing/sources

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: 📦 Packages

   packages/index
