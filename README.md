# IRCAM


IRCAM is a 3D-printed digital night-vision monocular shaped like a classic PVS-14 goggle. It runs on an ESP32-S3 camera board paired with a 2.0" screen and an 850nm infrared LED ring so we can see clearly in pitch-black rooms or outdoors at night. I designed the housing around my -6.00D (600°) nearsightedness using a D42 F50 biconvex glass lens which lets me look straight through the eyepiece without wearing my glasses. (pls read the bottom for stuff to take note)

INSTRUCTIONS BELOW:

Features:

1. Myopia suitable (-6.00D): Instead of forcing me to wear glasses behind the eyepiece, the internal shelf places the 2.0" screen 3.85 cm away from the D42 F50 glass lens so my naked eye can focus on it properly. If someone with normal 0.00D vision wants to use it, just swap the glass for a D42 F38 lens.
2. Active 850nm infrared light: Since camera sensors still need a light source in total darkness, a 48-LED 850nm IR ring will be the light source (invisible from naked eye) boosted from 5V USB-C up to 12V using an MT3608 step-up converter.
3. Inner camera tube: Infrared LEDs spread light wide and can easily bounce off inside walls straight into the camera lens. I added a smaller inner tube around the camera lens inside the main front barrel to block all sideways IR glare (in 3d files)
4. Instant auto-boot White Phosphor display: Once the firmware is uploaded, plugging in power into the device will automatically boot the screen into black-and-white (White Phosphor) mode with the backlight dimmed to 35% so it doesn't blind the eye in the dark.
5. Dual USB-C power ports: The two side-by-side USB-C cutouts allow a powerbank to power the ESP32/screen and the 12V IR boost board separately, so can unplug the IR light anytime while keeping the screen running.

   




| Parts(incl components not in schematics)                          | Qty | Price(USD) | Link                                                                                                                                                                                                                                                         |
|-------------------------------------------------------------------|-----|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                                                   |     |            |                                                                                                                                                                                                                                                              |
| 2.0 Inch TFT LCD Display Module                                   | 1   | 2.87       | https://www.aliexpress.com/item/1005009954957691.html?spm=a2g0o.cart.0.0.4a8e38daxvYDlw&mp=1&pdp_npi=6%40dis%21SGD%21SGD+4.66%21SGD+3.73%21%21SGD+3.73%21%21%21%400be71e1917979441605065694e0eb2%2112000050678371509%21ct%21SG%216710596671%21%211%210%21    |
| MT3608_5Vto12V-boost                                              | 1   | 1.32       | https://www.aliexpress.com/item/1005002639255859.html?spm=a2g0o.cart.0.0.4a8e38daxvYDlw&mp=1&pdp_npi=6%40dis%21SGD%21SGD+1.77%21SGD+1.72%21%21SGD+1.72%21%21%21%400be71e1917979441605065694e0eb2%2112000037291280809%21ct%21SG%216710596671%21%211%210%21    |
| 850nm_IRLED(12V)                                                  | 1   | 2.85       | https://www.aliexpress.com/item/32785169294.html?spm=a2g0o.cart.0.0.4a8e38daxvYDlw&mp=1&pdp_npi=6%40dis%21SGD%21SGD+4.99%21SGD+3.71%21%21SGD+3.71%21%21%21%400be71e1917979441605065694e0eb2%2163358461522%21ct%21SG%216710596671%21%211%210%21               |
| Male to Male jumper wires                                         | 1   | 1.14       | https://www.aliexpress.com/item/1005006205169394.html?spm=a2g0o.cart.0.0.4a8e38daxvYDlw&mp=1&pdp_npi=6%40dis%21SGD%21SGD+6.47%21SGD+1.48%21%21SGD+1.48%21%21%21%400be71e1917979441605065694e0eb2%2112000036267230288%21ct%21SG%216710596671%21%211%210%21    |
| D42 F50 biconvex lens                                             | 1   | 2.15       | https://www.aliexpress.com/item/1005005159502740.html?spm=a2g0o.cart.0.0.4a8e38daxvYDlw&mp=1&pdp_npi=6%40dis%21SGD%21SGD+3.71%21SGD+2.80%21%21SGD+2.80%21%21%21%400be71e1917979441605065694e0eb2%2112000031919676538%21ct%21SG%216710596671%21%211%210%21    |
| ESP32-S3 N16R8 CAM Development Board WiFi+Bluetooth Module OV2640 | 1   | 8.46       | https://www.aliexpress.com/item/1005009603118642.html?spm=a2g0o.cart.0.0.4a8e38dazxcyz4&mp=1&pdp_npi=6%40dis%21SGD%21SGD+28.14%21SGD+11.01%21%21SGD+11.01%21%21%21%402140f2bd17979438524218111e0f33%2112000049603764966%21ct%21SG%216710596671%21%211%210%21 |
| Tax+Shipping                                                      |     | 3.83       |                                                                                                                                                                                                                                                              |
| Total                                                             |     | 22.62      |                                                                                                                                                                                                                                                              |








The extra biconvex lens (outside of wiring) is used to allow the device to be used as a mono NVG goggle so the eye can focus on the screen despite the enclosed distance. The main cover for all components would be 3d printed which is not in the BOM (Bill Of Materials). Hence, 3d printing material will be excluded in the BOM, and PLA will be used for the 3d compartment




Wiring:

![](renders/Screenshot%202026-12-08%20002750.png)

This is a KiCad render of how the wiring should look like, everything is connected by the green lines and the components(labelled clearly) are represented through pins, e.g. conn01x02 pins




3D MODELS:

You can view and inspect the full editable 3D model directly on Onshape, and all exported .step files are saved inside the /3d files/ folder. The enclosure will be (preferbly) 3D printed in black PLA (using filament I already own, so it is excluded from the BOM). The housing can technically not need a 3d printed case, as cardboard also works(precision will be harder to achieve)

3D model link (Onshape): https://cad.onshape.com/documents/4f80ab471cd900dc08c0740b/w/b20124748019e2b5f2f17948/e/fdd4750fc37ee1d332bd7cbc?renderMode=0&uiState=6b1e9ce717b07f3cd7043284



![](renders/Screenshot%202026-12-13%20202522.png)

This is the cover that is supposed to be placed on the main body (picture below), it is the same thickness at 3mm, so after all electronic components are assembled, then glue them shut (superglue or other strong adhesives). This is important to keep the electronics in and prevent external light from getting in which ruins the quality of the device.

![](renders/Screenshot%202026-12-13%20202550.png)

The main housing has a side cutout wide enough for two USB-C plugs to power the microcontroller and the IR illuminator. Inside the body, there is a raised bar positioned 3.85 cm from the eyepiece pocket to hold the 2.0" display at the right focal distance for my -6.00D right eye (to provide a reference to place).

![](renders/Screenshot%202026-12-13%20202609.png)

This is the frontal view, the outer tube is to contain the infrared lights, the rectangular 4mmx4mm hole is for the infrared light cables which is attached to the MT3608 step-up boost converter (5V to 12V) inside the main body. The internal tube is to prevent the exterior infrared lights from bouncing inside the outer tube which creates too much visual glare






Things to take note:

-To reduce glare and lighting clutter in case outside light were to enter, use black filament to print or line the inside with black paper or black electrical tape on the inside.
-Power source requires 2 USB-C cables 
-Make sure to test before gluing the device shut
-This is meant for people who have -6.00 myopia hence the D42 F50 lens, pls switch lens for different vision like D42 F38 for normal vision
-Filament is excluded from BOM as any PLA works e.g. BambuLab PLA Basic black (preferably black) (which I already own)



