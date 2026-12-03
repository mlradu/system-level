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

Using agentic AI
~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Open a terminal with CTRL + ALT + T. By default, a new terminal session opens in your user's (`analog`)
   home directory. In here, create a new directory for the Analog Attach project
   and navigate to it, by running the following commands:

   .. code-block:: bash

     mkdir attach-agent-proj
     cd attach-agent-proj

2. Run the following commands to install the Analog Attach Claude Code Skill:

   .. code-block:: bash

      analog-attach config backend linux
      analog-attach skill install analog-attach-linux

   You should see the following message:

   .. image:: aattach_agent/1_install_skill.png

3. Open a new Claude Code session, by running:

   .. code-block:: bash

      claude

   You should be greeted by the Claude Code first-time setup wizard. Press Enter to continue.

   .. image:: aattach_agent/2_claude_setup.png

4. Log in with your Claude Code Enterprise Account. Select the first login option,
   "Claude account with subscription", and press Enter. Follow the login steps using
   your analog.com email address.

   .. image:: aattach_agent/3_claude_login.png

5. After successfully logging in, select the "Yes, I trust this folder" option and press Enter.

   .. image:: aattach_agent/4_trust_folder.png

   You should now see the Claude Code session interface:

   .. image:: aattach_agent/5_claude_launched.png

6. Enter the following prompt in the Claude Code session and press Enter:

   .. code-block:: text

      Using your Analog Attach skill, create a project in this folder. Connect an ADXL355 accelerometer to a Cora Z7
      board, on the spi0 bus with chip select 0. Set the maximum SPI clock frequency to 1MHz. Build it as a full
      device tree binary, named devicetree.dtb. The kernel source tree can be found in ~/linux and the base device
      tree is at ~/linux/arch/arm/boot/dts/xilinx/zynq-coraz7s.dts. If there are any prerequisites needed, for Analog
      Attach, install them. After building, give me the path to the resulting device tree binary.

   Claude may ask for your permission before running some commands or installing
   prerequisites. Review each request and approve it to let the agent continue.

   If everything went well, Claude should finish by outputting the path to the
   resulting device tree binary (``devicetree.dtb``).


.. collapsible:: Alternate option: Using the Analog Attach GUI

   1. Open a terminal. By default, a new terminal session opens in your user's (`analog`)
      home directory. In here, create a new directory for the Analog Attach project
      and navigate to it, by running the following commands:

      .. code-block:: bash

        mkdir attach-gui-proj
        cd attach-gui-proj

   2. Launch the Analog Attach GUI:

      .. code-block:: bash

        analog-attach gui

      The GUI is served locally, and the terminal will display the link to it. Hold Ctrl and
      click on the link (`http://127.0.0.1:5177`) to open it in your web browser.

      .. image:: aattach_gui/1_launch_gui.png
         :width: 600px

      You will now be presented with the project setup wizard, which prompts you for the type
      of project you want to create. Select `Linux`.

      .. image:: aattach_gui/2_linux.png
         :width: 600px

      The console at the bottom of the window shows the equivalent `analog-attach` command,
      together with its output, for every action you perform in the GUI.

      The next step asks for the path to a Linux kernel source tree. A usable source tree is
      already cloned on your workstation in `/home/analog/linux`; it is listed under `Found`.
      Select it and click Next Step. The Analog Attach tool will now index all available device
      tree bindings in the kernel source tree; this will take a few seconds.

      .. image:: aattach_gui/3_source_tree.png
         :width: 600px

      You will now be prompted to select the base device tree used in this project. Start typing
      `coraz7s` into the path field (1) and select `xilinx/zynq-coraz7s.dts` (2) once it appears
      in the search results. Click Next Step.

      .. image:: aattach_gui/4_select_dt.png
         :width: 600px

      Set the workfile name to be `devicetree.dtso` (1). Because the default bootloader used on the Cora-Z7
      cannot load device tree overlays (the default output for Analog Attach), you have to set the `output` to
      `devicetree` (2), so that a full device tree binary is generated. Click Create Overlay (3).

      .. image:: aattach_gui/5_config.png
         :width: 600px

      The project should now be initialized and you should be presented with the following window:

      .. image:: aattach_gui/6_newproj.png
         :width: 600px

   3. Add the ADXL355 accelerometer to the device tree

      Click Add Device. In the window that opens, type `adxl355` into the search field (1) and
      select `adi,adxl355` (2) from the list.

      .. image:: aattach_gui/7_search_adxl.png
         :width: 600px

      The Analog Attach GUI will ask you for the details of the device. Leave the `Empty node`
      option selected, make sure the bus is `spi0` and the chip select is `0`. The `spi0` bus is
      disabled in the base device tree, but it needs to be enabled for the ADXL355 to work in our
      system; keep the `Turn spi0 on` option ticked. Click Add Device.

      .. image:: aattach_gui/8_add_adxl.png
         :width: 600px

      The ADXL355 has now been added to the device tree, under `spi0`, and its properties are
      presented on the right:

      .. image:: aattach_gui/9_add_property.png
         :width: 600px

      We also have to set the maximum clock frequency of the device. Click Add Property, type
      `spi-max-frequency` and select it from the list.

      .. image:: aattach_gui/10_max_freq.png
         :width: 600px

      Type in `1000000` (1 MHz) and click Add spi-max-frequency.

      .. image:: aattach_gui/11_1MHz.png
         :width: 600px

   4. Build the device tree

      The property should now be listed among the properties of the ADXL355. To validate the
      current state of the device tree, click Validate (1). The `Valid` badge in the top bar
      should be displayed, meaning the tool reports no errors. Now click Build Devicetree (2).

      .. image:: aattach_gui/12_adxl_full.png
         :width: 600px

      The console should inform you the build completed successfully and that `devicetree.dtb`
      was built. You can ignore the warning about a duplicate unit-address for `/memory@0`,
      it comes from the base device tree.

      .. image:: aattach_gui/13_build_result.png
         :width: 600px

      The generated files can be found in the `build` directory of your project.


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

#. Click the **Write** button to begin writing the image to the SD card and then write again the password.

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
 
#. Click **Apply**.

#. Click **Local files**.

#. Select the ``BOOT.BIN`` located at ``/home/analog/datax-kuiper-workshop/BOOT.BIN`` and then click **Open** and **Apply**.

#. Select the ``devicetree.dtb`` generated in Exercise 1, located at ``/home/analog/attach-agent-proj/devicetree.dtb`` and then click **Open** and **Apply**.

#. Click **Done**.

#. Click **Safe eject** to safely eject the SD card from the workstation.

#. Remove the SD card from the adapter and insert it into the Cora Z7S board, and then connect the power cable to the Raspberry Pi.

#. Connect to the Cora Z7S board to the Raspberry Pi and confirm it is booting.

   .. code-block:: bash

      ssh analog@analog.local

Exercise 5: Running an Example
-------------------------------------------------------------------------------

In this exercise, you will run an example to verify the setup.

Steps
~~~~~

#. Check ADXL355 connection using `iio_info`. Note that this command is run on the Cora board, since you are connected to it from the last exercise.

   .. code-block:: bash

      iio_info

#. Exit the ssh connection.

   .. code-block:: bash

      exit

#. Run the `iio_info` command once again, this time from the RPi5 Workstation. You should see the same ADXL355 data.

   .. code-block:: bash

      iio_info -u ip:analog.local

#. Run Tilt Maze game.

   .. code-block:: bash

      python3 /home/analog/tilt_maze/game.py --fullscreen


Cleanup
-------------------------------------------------------------------------------

After completing all exercises, log out of the Claude Code instance used in
Exercise 1:

#. Open a terminal and start a Claude Code session:

   .. code-block:: bash

      claude

#. Log out:

   .. code-block:: bash

      /logout
