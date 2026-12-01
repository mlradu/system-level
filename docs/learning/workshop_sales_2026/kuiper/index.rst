.. collection:: Hands-on Activities
   :subtitle: Kuiper hands-on exercises for the Sales 2026 workshop.
   :label: workshop

   Hands-on exercises covering device tree generation, Kuiper image building,
   SD card flashing, boot configuration, and running examples.

   system-level:
     - .

Hands-on Activities
===============================================================================

Hardware Setup
-------------------------------------------------------------------------------


Ensure you have the following hardware setup available:

**Workstation: Raspberry Pi 5**

| 1 x Raspberry Pi 5
| 1 x SD card
| 1 x Power cable (USB-C)
| 1 x HDMI cable (micro-HDMI to HDMI)
| 1 x Mouse and keyboard dongle
| 1 x Ethernet cable
| 1 x Multi adapter (USB hub with SD card reader)

.. figure:: pi5.png
   :alt: Raspberry Pi 5 workstation setup
   :width: 600
   :align: center

   Raspberry Pi 5 workstation setup

**Target: Cora Z7S with ADXL355**

| 1 x Digilent Cora Z7S board
| 1 x ADXL355 accelerometer (attached via PMOD)
| 1 x SD card
| 1 x Power cable (USB)
| 1 x Ethernet cable

.. figure:: cora.png
   :alt: Cora Z7S with ADXL355 target setup
   :width: 600
   :align: center

   Cora Z7S with ADXL355 target setup

Exercise 1: Generate a DTB with Analog Attach
-------------------------------------------------------------------------------

In this exercise, you will generate a Device Tree Blob (DTB) using
Analog Attach.

Steps
~~~~~


Exercise 2: Build a Kuiper Image using Kuiper Imager
-------------------------------------------------------------------------------

Kuiper Imager can customize a basic Kuiper image by installing only the features
you need, without building from scratch. In this exercise, you will use it to
build a custom image for CoraZ7S workshop exercise.

Steps
~~~~~

#. Open Kuiper Imager from the Application menu in the top-right corner of the
   screen.

   .. figure:: 2.1.png
      :alt: Opening Kuiper Imager from the Application menu
      :width: 600
      :align: center

      Kuiper Imager in the Application menu under Accessories.

#. Click the **Download release** button to open the Release Menu. This menu
   lists the available release variants. For this workshop, the image has already
   been downloaded.

   .. figure:: 2.2.png
      :alt: Kuiper Imager Release Menu
      :width: 600
      :align: center

      Release Menu showing available Kuiper image variants.

#. Close the Release Menu.

#. Click on **Choose file** and select the basic Kuiper image located at:

   .. code-block:: bash

     /home/analog/datax-kuiper-workshop/image_kuiper_32_basic_2026.1.0.img

   This image was downloaded before the workshop for timing purposes.

#. Click the **Customize** button to open the Customization Menu. Select the
   **libiio** feature.

   .. figure:: 2.3.png
      :alt: Kuiper Imager Customization Menu with libiio selected
      :width: 600
      :align: center

      Customization Menu with the libiio feature selected.

#. Click the **Customize** button to start the custom image build and enter password **analog**.

#. Wait for the build to complete (< 1 min).

#. Click **Done** to close the customization menu. The custom image is built in place and can be
   found at the same path:

   .. code-block:: bash

     /home/analog/datax-kuiper-workshop/image_kuiper_32_basic_2026.1.0.img

Exercise 3: Flash Kuiper on SD Card using Kuiper Imager
-------------------------------------------------------------------------------

In this exercise, you will flash the custom Kuiper image built in Exercise 2
onto an SD card using Kuiper Imager.

Steps
~~~~~

#. Verify that the custom image from Exercise 2 is selected as the input file.

   .. figure:: 3.1.png
      :alt: Kuiper Imager with the custom image selected
      :width: 600
      :align: center

      Kuiper Imager with the custom image selected and ready to flash.

#. Take the SD card from the Cora Z7S, insert it into the multi adapter and
   connect it to the Raspberry Pi. Select the SD card as the target drive.

   .. figure:: 3.2.png
      :alt: Kuiper Imager with SD card selected as target drive
      :width: 600
      :align: center

      Kuiper Imager with the SD card selected as the target drive.

#. Uncheck the **Verify after writing** checkbox.

   .. note::

      Normally, leaving "Verify after writing" enabled is recommended to catch
      write errors. It is disabled here only to save time during the workshop.

#. Click the **Flash** button to begin writing the image to the SD card and then write again the password.

#. Wait for the flash to complete. This takes approximately 10 minutes due to
   hardware speed limitations.

#. Once the flash is complete, do **not** remove the SD card from the adapter.
   It is needed for Exercise 4.

Exercise 4: Configure Boot Partition using Kuiper Imager
-------------------------------------------------------------------------------

The custom Kuiper image is now on the SD card, but it is configured to boot on a
Raspberry Pi by default. To boot on a Cora Z7S (Zynq) with the ADXL355, three
things must be placed on the boot partition:

- A **Linux kernel** and generic platform files — provided by
  selecting an existing Cora Z7S project in Kuiper Imager.
- The **device tree** generated in Exercise 1 — describes the ADXL355 attached
  to the board.
- A matching **BOOT.BIN** — prepared beforehand for this setup.

Kuiper Imager handles both steps: first select the platform project for the
kernel and generic files, then point it to the custom local files.

Steps
~~~~~

#. In Kuiper Imager, click **Configure projects** in the Storage section to open
   the Configuration Menu.

   .. figure:: 4.1.png
      :alt: Kuiper Imager Configure card dialog with project table
      :width: 600
      :align: center

      Configure card dialog showing available projects by platform.

#. From the project table, select any project targeting the **coraz7s** board.
   This provides the Linux kernel and uEnv.txt files for the Cora Z7S
   platform.

   .. figure:: 4.2.png
      :alt: Configure card dialog with a coraz7s project selected
      :width: 600
      :align: center

      Selecting a coraz7s project from the project table.

#. Click **Local files**.

#. Select the device tree generated in Exercise 1 and the custom ``BOOT.BIN``
   located at:

   .. code-block:: bash

     /home/analog/datax-kuiper-workshop/

   .. figure:: 4.3.png
      :alt: File picker with BOOT.BIN and devicetree.dtb selected
      :width: 600
      :align: center

      Selecting BOOT.BIN and devicetree.dtb from the datax-kuiper-workshop directory.

#. Click **Open**, then click **Apply**, and then **Done** to write the configuration to the SD
   card.

#. Click **Safe eject** to safely eject the SD card from the workstation.

#. Remove the SD card from the adapter and insert it into the Cora Z7S board, and then connect the power cable to the Raspberry Pi.

#. Connect to the Cora Z7S board to the Raspberry Pi and confirm it is booting.

   .. TODO: Add connection instructions — picocom or ssh command.

Exercise 5: Running an Example
-------------------------------------------------------------------------------

In this exercise, you will run an example to verify the setup.

Steps
~~~~~

