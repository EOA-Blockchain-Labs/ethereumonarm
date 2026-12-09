Installation
============

.. meta::
   :description lang=en: Install Ethereum on ARM on NanoPC-T6, Rock 5B/5B+/5T, Orange Pi 5 Plus, Orange Pi 6 Plus, Radxa Dragon Q8B and Raspberry Pi 5. Flash Armbian, run one command, and get a full Ethereum node.
   :keywords: Ethereum on ARM install, Armbian Ethereum node, install.sh, NanoPC-T6 Ethereum, Rock 5B node, Orange Pi Ethereum, Raspberry Pi 5 Ethereum

Ethereum on ARM is installed on top of a stock **Armbian** image with a single command. The installer
sets up the NVMe disk, creates the ``ethereum`` user, and installs every Ethereum client, the monitoring
stack and the system configuration.

.. grid:: 1 2 2 3
   :gutter: 2

   .. grid-item-card:: 1️⃣ Flash Armbian
      :link: flash-armbian
      :link-type: ref
      :text-align: center
      :class-card: sd-border-primary

      💾

      Write the Armbian minimal image to a microSD card

   .. grid-item-card:: 2️⃣ Run the installer
      :link: run-the-installer
      :link-type: ref
      :text-align: center
      :class-card: sd-border-primary

      ⚙️

      Log in as root and run one command

   .. grid-item-card:: 3️⃣ Log in
      :link: after-the-installation
      :link-type: ref
      :text-align: center
      :class-card: sd-border-primary

      🚀

      Log in as ``ethereum`` after the automatic reboot


Requirements
------------

* **A supported board with at least 16 GB of RAM** (see below). The installer stops on boards with less.
* **NVMe SSD**: M.2 NVMe SSD with **at least 2 TB** (4 TB recommended for future growth). A high-end or
  mid-range disk is required for sync performance.

  * The disk only has to be **installed in the board**. Do not partition, format or mount it: the
    installer does it and mounts it as ``/home``.
  * For **Raspberry Pi 5**, you need an NVMe HAT. See the :doc:`RPi5 Storage Guide <../running-a-node/rpi5-storage>`.

* **microSD card** for the operating system: 32 GB or more, A1/A2 class recommended.
* **Ethernet cable** with internet access. The installer downloads all clients during the installation.
* **Power supply**: official or high-quality power supply for your board.

.. warning::
   Avoid NVMe disks with a **Phison controller** due to known Linux kernel compatibility issues.
   Check the `SSD Compatibility List <https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit>`_ before purchasing.

.. admonition:: Why is the operating system on a microSD card and not on the NVMe disk?
   :class: tip

   Keeping the OS and the blockchain data on two different devices means each one can back up the other:

   * Your client settings (``/etc/ethereum``), the ``ethereum`` user's crontab and Tailscale state are
     backed up from the microSD card to the NVMe disk.
   * Critical data from the NVMe disk is backed up to the microSD card.

   If **either** device fails, replace it and run the installer again: your configuration is restored
   automatically and, if the NVMe disk survived, the chain does not need to sync again. The OS also
   doesn't write to the data disk.


Supported Devices
-----------------

Check that your board is in this list and download its **Armbian minimal** image from the linked page.

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Board
     - Armbian image
     - Notes
   * - NanoPC-T6
     - `armbian.com/boards/nanopct6 <https://armbian.com/boards/nanopct6>`_
     - Recommended (16 GB RAM model)
   * - Radxa Rock 5B
     - `armbian.com/boards/rock-5b <https://armbian.com/boards/rock-5b>`_
     - Recommended
   * - Radxa Rock 5B+
     - `armbian.com/boards/rock-5b-plus <https://armbian.com/boards/rock-5b-plus>`_
     - Two NVMe slots: see ``--nvme`` below
   * - Radxa Rock 5T
     - `armbian.com/boards/rock-5t <https://armbian.com/boards/rock-5t>`_
     -
   * - Orange Pi 5 Plus
     - `armbian.com/boards/orangepi5-plus <https://armbian.com/boards/orangepi5-plus>`_
     - 32 GB RAM recommended for a supernode
   * - Orange Pi 6 Plus
     - `armbian.com/boards/orangepi6-plus <https://armbian.com/boards/orangepi6-plus>`_
     - UEFI board
   * - Radxa Dragon Q8B
     - `armbian.com/boards/radxa-dragon-q8b <https://armbian.com/boards/radxa-dragon-q8b>`_
     - UEFI board
   * - Raspberry Pi 5 (not recommended)
     - `armbian.com/boards/rpi4b <https://armbian.com/boards/rpi4b>`_
     - 16 GB model and an NVMe HAT required. The Armbian image for Raspberry Pi 4 also runs on the Raspberry Pi 5

For hardware recommendations and purchase links, see :doc:`../overview/supported-hardware`.

.. note::
   Other ARM64 boards running Armbian may work, since the installer detects the hardware itself, but they
   are not tested or supported.


Installation Guide
------------------

.. _flash-armbian:

Step 1: Flash Armbian
~~~~~~~~~~~~~~~~~~~~~

Download the **minimal** image based on **Ubuntu** for your board: **Resolute** (26.04) or **Noble**
(24.04).

.. important::
   Choose an **Ubuntu**-based image. The installer stops on Debian-based Armbian images (Bookworm, Trixie),
   because the Ethereum on ARM packages are built for Ubuntu.

.. tab-set::

   .. tab-item:: 🖱️ GUI Method (Recommended)

      **Using balenaEtcher** (Windows/Mac/Linux)

      1. **Insert the microSD card** into your computer.
      2. **Download** `balenaEtcher <https://etcher.balena.io/>`_.
      3. **Open balenaEtcher** and select:

         * The downloaded Armbian image (``.img.xz``, no need to extract it)
         * Your microSD card
         * Click "Flash!"

      .. tip::
         balenaEtcher verifies the card after writing it, so you don't need to check it yourself.

   .. tab-item:: 💻 Command Line

      **For Linux/Mac Users**

      1. **Insert the microSD card** into your computer.

      2. **Identify your microSD device** (e.g., ``/dev/mmcblk0`` or ``/dev/sdX``):

         .. code-block:: bash

            # Linux
            lsblk
            # Mac
            diskutil list

      3. **Extract and flash** the image (replace the file and device names):

         .. code-block:: bash

            xz -dc Armbian_<version>_<board>_resolute_current_<kernel>_minimal.img.xz | \
              sudo dd bs=1M of=/dev/mmcblk0 conv=fsync status=progress

      .. warning::
         ``dd`` overwrites the target device. Double-check the device name to avoid data loss.

Then:

1. Insert the **microSD card** into your board.
2. Check that the **NVMe SSD** and the **Ethernet cable** are connected.
3. Power on the board.

.. note::
   The board must boot from the **microSD card**. If the NVMe disk (or the eMMC on the NanoPC-T6) already
   contains an operating system, some boards boot from it instead. After logging in, run ``lsblk`` and check
   that ``/`` is on ``mmcblk…``. The installer refuses to touch a disk that holds the running system.

.. _first-login:

Step 2: First Login
~~~~~~~~~~~~~~~~~~~

Log in as ``root``, either with a monitor and keyboard or over SSH (Armbian allows root SSH login on the
first boot):

.. code-block:: bash

   ssh root@<your_board_IP>

* **User**: ``root``
* **Password**: ``1234``

Armbian then runs its first-login wizard:

1. **Set a new root password** (required). It is only used until the installation finishes: the
   installer locks the ``root`` account at the end.
2. **Choose a shell**: select ``bash``.
3. **Create a user**: **leave the username empty to skip this step**. The installer creates its own
   ``ethereum`` user and removes other user accounts (their home directories are kept).

See :ref:`finding-your-ip` if you don't know the board's address.

.. _run-the-installer:

Step 3: Run the Installer
~~~~~~~~~~~~~~~~~~~~~~~~~

As ``root``, run:

.. code-block:: bash

   curl -fsSL https://raw.githubusercontent.com/EOA-Blockchain-Labs/ethereumonarm/main/install.sh | sudo bash

The installer:

1. Checks the board: ARM64, at least 16 GB of RAM, Armbian based on Ubuntu Resolute or Noble, and an NVMe disk of at least 2 TB.
2. **Shows a plan** of what it will do with the NVMe disk, ``/home`` and the existing users, and
   **asks for confirmation**. Nothing is changed before you answer ``y``.
3. Prepares the NVMe disk and mounts it as ``/home``, creates the ``ethereum`` user, sets the hostname,
   and configures swap (2x RAM, max 24 GB) and NTP.
4. Installs the Ethereum on ARM repository, all execution and consensus clients, the monitoring stack
   (Prometheus, Grafana) and utilities.
5. Locks the ``root`` account and reboots the board.

The installation takes a while, because it downloads every client. Keep the board powered and connected.

.. danger::
   **What happens to the NVMe disk**

   * **ext4 first partition** (for example an existing Ethereum on ARM node): **kept**, data preserved.
   * **New or empty disk**: formatted.
   * **Any other filesystem** (NTFS, exFAT, APFS, XFS, btrfs, LVM, RAID, LUKS…): **FORMATTED, all data is lost.**
   * **ext4 that is not the first partition**: the installer stops without changing anything.

   The plan always shows the action (``KEEP`` or ``FORMAT``) before anything happens. Back up anything you need first.

.. tip::
   To read the script and see the plan before installing anything:

   .. code-block:: bash

      curl -fsSLO https://raw.githubusercontent.com/EOA-Blockchain-Labs/ethereumonarm/main/install.sh
      less install.sh
      sudo bash install.sh --plan     # read-only: shows what would happen, changes nothing
      sudo bash install.sh            # install

**Installer options**

Options go after ``bash -s --`` when piping from ``curl``
(e.g. ``curl -fsSL <URL> | sudo bash -s -- --plan``), or directly after ``install.sh`` when running a
downloaded copy.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Option
     - Description
   * - ``--plan``
     - Run the checks and show the plan only. Nothing is changed.
   * - ``-y``, ``--yes``
     - Do not ask for confirmation (unattended installation).
   * - ``--nvme /dev/nvmeXn1``
     - NVMe disk to use when the board has more than one (by default the first one, e.g. ``nvme0n1``).
   * - ``--keep-users``
     - Do not remove the user accounts that already exist on the system.
   * - ``--no-reboot``
     - Do not reboot at the end.
   * - ``-h``, ``--help``
     - Show all options.

.. _after-the-installation:

Step 4: Log In
~~~~~~~~~~~~~~

The board **reboots automatically one minute** after the installation. Then log in via SSH or with a
monitor and keyboard:

* **User**: ``ethereum``
* **Password**: ``ethereum``

You must change the password at the first login. The ``root`` account is locked, so the root password you
set in Step 2 no longer works: use ``sudo`` from the ``ethereum`` user instead.

.. code-block:: bash

   ssh ethereum@<your_board_IP>

The hostname changes to ``ethereumonarm-<board>-<id>`` (e.g. ``ethereumonarm-rock5b-a1b2c3d4``), which makes
the board easy to spot in your router's client list.

.. warning::
   **Firewall disabled**: the system firewall (UFW) is installed but **not enabled**. If your node has a
   public IP, see :doc:`../system/security` to enable and configure it.

The complete installation log is in ``/var/log/eoa-install.log``.

You can now start your clients: see :doc:`starting-node`.

.. _finding-your-ip:

Finding your IP Address
~~~~~~~~~~~~~~~~~~~~~~~

* **Router admin page**: check the client list. Before the installation the board shows the Armbian
  default hostname (usually the board name); after it, ``ethereumonarm-…``.
* **Network scan**: use tools like ``nmap`` or ``fping``:

  .. code-block:: bash

     sudo nmap -sn 192.168.1.0/24


System Maintenance
------------------

Update Ethereum Packages
~~~~~~~~~~~~~~~~~~~~~~~~

The system includes an alias to update the Ethereum clients and tools. Run:

.. code-block:: bash

   update-ethereum

This command fetches the latest packages from the Ethereum on ARM repository and installs **all supported clients and tools**.

.. warning::
    This command installs **all available packages** (Geth, Nethermind, Lighthouse, Teku, etc.), even if
    you only use some of them. To update only your installed packages, use the standard APT commands:

    .. code-block:: bash

       sudo apt update && sudo apt upgrade

Reinstalling the OS or Replacing the microSD Card
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To reinstall the operating system (for example, to move to a newer Armbian release or after a microSD card
failure) **without losing your chain data or settings**:

1. If the node still runs, back up the latest configuration to the NVMe disk. The backup also runs daily
   on its own:

   .. code-block:: bash

      ethereumonarm-config-sync.sh

2. Flash a new Armbian image to the microSD card (:ref:`Step 1 <flash-armbian>`).
3. Log in as root and run the installer again (:ref:`Steps 2 and 3 <first-login>`).

The installer keeps the existing ext4 data on the NVMe disk, reuses the ``ethereum`` home directory, and
restores your ``/etc/ethereum`` client settings and crontab from the backup. The plan lists every backup it
found before you confirm.

.. note::
   Running the installer again on a working node is also safe: existing data, settings and the
   ``ethereum`` password are preserved.

Clean Reinstallation (Wipe the NVMe Disk)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To start from scratch and **erase all data** on the NVMe disk:

1. On your current node, create the format flag file:

   .. code-block:: bash

      touch /home/ethereum/.format.me

2. Run the installer again. The plan shows ``NVMe action: FORMAT - format flag file found``. Confirm it
   to wipe and reformat the disk.

.. note::
   The flag file only takes effect when the installer runs: rebooting alone does nothing.


Troubleshooting
---------------

* **The installer stops with an error**: it explains why and changes nothing. Common causes:

  * Less than 16 GB of RAM.
  * The image is not Armbian based on Ubuntu Resolute or Noble (see :ref:`Step 1 <flash-armbian>`).
  * No NVMe disk of at least 2 TB was found (check that it is seated correctly with ``lsblk``).
  * The NVMe disk holds the running system: boot from the microSD card instead.

* **Board with two NVMe disks**: the first one (``nvme0n1``) is used by default; the plan shows which one.
  Choose another with ``--nvme /dev/nvme1n1``.
* **Something failed during the installation**: check ``/var/log/eoa-install.log``, fix the cause (often
  the network) and run the installer again. It is safe to re-run.
* **LEDs not blinking?** Check your power supply voltage and cable connection.
* **No network?** Make sure the Ethernet cable is plugged in *before* powering on.
* **Boot loops?** Check that your power supply delivers enough current (PD 30W+ recommended for Rock 5B/NanoPC-T6).
