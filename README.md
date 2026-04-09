# eet-solmate-sun2plug-gen1-EOL

leeting go my solmate gen1

just to say - i think its super repairable and i want to have customers have a chance to maybe repair this unit
this is an inoffical documentation based on what i found and see on my disassambled eet solmate gen1

The EET SolMate (Gen 1) is a pioneering "plug-and-play" solar storage system designed specifically for apartments and balconies. Developed by the Austrian startup Efficient Energy Technology (EET) around 2017–2018, it was one of the first systems to combine solar panels with a compact battery storage unit that plugs directly into a standard wall outlet.

Key Features of Gen 1
The original SolMate was designed for urban residents who don't have access to their own roof but want to generate and store their own green energy.

Net-Detection Technology: This is its "secret sauce." The system monitors the power flow at the outlet to detect how much electricity your home is currently consuming. It then feeds in exactly that amount from the battery or panels, preventing you from "gifting" excess power to the grid.

Plug-and-Play: It requires no electrician for installation. You hang the panels on your balcony, connect them to the storage unit, and plug the unit into a 230V socket.

Off-Grid Capability (Island Mode): Unlike many standard balcony solar setups, the SolMate Gen 1 features an integrated socket on the side of the battery. In the event of a power outage, you can plug devices directly into the unit to use it as an emergency power supply.

## pros and cons gen1

* 0°C to 35°C
* (-) could not load the battery from grid best for complete off-grid soltions with low
* net-detection works for 1phase circits best, for houses its better tu have shelly3em or other products to integrate
* heavy and bulky solution but "all in one" and plug and play

## pinout docs for diagnose

* Documentation files in doc/ with short descriptions:

* [doc/bms.md](doc/bms.md): BMS communication — protocols, commands, parameters and implementation pointers.
* [doc/debug.md](doc/debug.md): Debug and runtime diagnostics — useful service/logging commands and examples.
* [doc/gpio_battery_temperature_summary.md](doc/gpio_battery_temperature_summary.md): GPIO, temperature and battery overview — pins, sensors, and usage.
* [doc/raspi_gpio_hardware_map.md](doc/raspi_gpio_hardware_map.md): Raspberry Pi GPIO hardware map — BCM pins, purposes and references.
* [doc/software.md](doc/software.md): Software & usage map — key external libraries and domain-specific components.
* [doc/solconn_ws_routes.md](doc/solconn_ws_routes.md): SolConn WebSocket API — routes overview and request/response examples.

* Image gallery (from disassembling solmate `doc/`):

![1_power1](doc/1_power1.jpg)
![1_power2](doc/1_power2.jpg)
![2_backview](doc/2_backview.jpg)
![2_open](doc/2_open.jpg)
![3_inverter_1](doc/3_inverter_1.jpg)
![3_inverter_2](doc/3_inverter_2.jpg)
![3_inverter_4](doc/3_inverter_4.jpg)
![3_inverter_5](doc/3_inverter_5.jpg)
![3_inverter_6](doc/3_inverter_6.jpg)
![4_cables](doc/4_cables.jpg)
![4_kabels_](doc/4_kabels_.jpg)
![6_raspiGPIO](doc/6_raspiGPIO.jpg)
![6_raspiLED](doc/6_raspiLED.jpg)
![6_raspi_3bv12](doc/6_raspi_3bv12.jpg)
![6_raspi_sd16gb](doc/6_raspi_sd16gb.jpg)
![8_inverter_inv500](doc/8_inverter_inv500.jpg)
![8_inverter_inv500_with_kables](doc/8_inverter_inv500_with_kables.jpg)
![8_lipo](doc/8_lipo.jpg)

* If you want, I can expand each `doc/*.md` into a short table with direct file links and example anchors, or reduce the gallery to thumbnails.
