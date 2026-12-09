.. _architecture:

.. meta::
   :description lang=en: Ethereum on ARM system architecture. Learn how the package builder, APT repository, and installer work together.
   :keywords: Ethereum node architecture, ARM package builder, FPM packaging, Armbian installer, Ansible, systemd services

======================
Project Architecture
======================

This page provides an overview of the Ethereum on ARM project architecture, illustrating how source code is transformed into distributed packages and installed on ARM boards.

High-Level Architecture
=======================

The project pipeline flows from upstream source code through our build systems to the packages consumed by end users.

.. image:: ../_static/images/schema-light.png
   :align: center
   :class: only-light
   :alt: Ethereum on ARM Architecture Schema

.. image:: ../_static/images/schema-dark.png
   :align: center
   :class: only-dark
   :alt: Ethereum on ARM Architecture Schema

1. **Package Builder**: Compiles binary packages (`.deb`) from upstream sources for ARM64.
2. **APT Repository**: Hosts these packages, allowing for standard `apt install` and updates.
3. **Installer**: ``install.sh`` runs an Ansible playbook on a stock Armbian system that prepares the NVMe disk, adds the APT repository and installs the packages.
4. **End Users**: Run the installer on a new board, or install individual packages with ``apt`` on an existing system.

Component Details
=================

1. FPM Package Builder
----------------------

Located in ``fpm-package-builder/``, this component is responsible for:

*   **Fetching Sources**: Downloading upstream releases or cloning repositories.
*   **Compilation**: Compiling binaries for ``linux/arm64`` (if not pre-built).
*   **Packaging**: Wrapping binaries, systemd services, and default configuration into Debian (`.deb`) packages.

**Directory Structure:**

.. code-block:: text

   fpm-package-builder/
   ├── l1-clients/        # Execution & Consensus clients (Geth, Prysm, etc.)
   ├── l2-clients/        # Layer 2 solutions (Optimism, Arbitrum)
   ├── infra/             # DVT, MEV-Boost, Monitoring
   └── utils/             # System utilities

2. Installer and Image Creation Tool
------------------------------------

*   **SBC Installer**: ``install.sh`` (repository root) installs ``git`` and Ansible on a stock **Armbian** (Ubuntu Noble or Resolute) system, downloads the Ansible playbook from ``image-creation-tool/ubuntu/sources/opt/ethereumonarm/ansible/`` and runs it: first a read-only plan, then the installation. See :doc:`/getting-started/installation`.
*   **Cloud Images**: ``image-creation-tool/cloud/`` uses **Packer** to build Amazon Machine Images (AMI) and other cloud formats (VHD, GCE).

.. note::
   Pre-built SBC images are no longer published. The SBC image builder in ``image-creation-tool/ubuntu/`` is kept only for development.

3. Configuration Standards
--------------------------

To ensure consistency across the ecosystem, all packages adhere to a strict standard:

*   **Service Management**: All clients run as **systemd** services.
*   **User Isolation**: Services run under the dedicated ``ethereum`` user.
*   **Config Location**: All environment flags are loaded from ``/etc/ethereum/<client>.conf``.
*   **Data Persistence**: Data is stored in ``/home/ethereum/.<client>``.

This standardization allows users to mix and match any combination of Execution and Consensus clients easily.
