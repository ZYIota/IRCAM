# IRCAM
This is an esp32 infrared camera that has a screen. It is shaped like a monocular night-vision goggle. (pls read the bottom for stuff to take note)


![](Screenshot%202026-12-08%20002750.png)

This is a KiCad render of how the wiring should look like, everything is connected by the green lines and the components(labelled clearly) are represented through pins, e.g. conn01x02 pins

| Parts(incl components not in schematics) |   |   | Qty | Price(USD) |   |   | Link                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------|---|---|-----|------------|---|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                          |   |   |     |            |   |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Esp_Wavshare                             |   |   | 1   | 15.14      |   |   | https://www.aliexpress.com/item/1005009823905285.html?spm=a2g0o.cart.0.0.2f0838daqbTvGs&mp=1&pdp_npi=6%40dis%21SGD%21SGD+21.76%21SGD+19.58%21%21SGD+19.58%21%21%21%402101737817966609826398015e0d28%2112000050284819275%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                          |
| MT3608_5Vto12V-boost                     |   |   | 1   | 1.14       |   |   | https://www.aliexpress.com/item/1005010621834245.html?spm=a2g0o.cart.0.0.2f0838daqbTvGs&mp=1&pdp_npi=6%40dis%21SGD%21SGD+3.77%21SGD+1.48%21%21SGD+1.48%21%21%21%402101737817966609826398015e0d28%2112000053002825074%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                             |
| 850nm_IRLED(12V)                         |   |   | 1   | 3.02       |   |   | https://www.aliexpress.com/item/32785169294.html?spm=a2g0o.cart.0.0.2f0838daqbTvGs&mp=1&pdp_npi=6%40dis%21SGD%21SGD+4.54%21SGD+3.91%21%21SGD+3.91%21%21%21%402101737817966609826398015e0d28%2163358461522%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                                        |
| OV5640                                   |   |   | 1   | 12.48      |   |   | https://www.aliexpress.com/item/1005013088236332.html?spm=a2g0o.cart.0.0.2f0838daqbTvGs&mp=1&pdp_npi=6%40dis%21SGD%21SGD+22.08%21SGD+16.14%21%21SGD+15.86%21%21%21%402101737817966609826398015e0d28%2112000060192793853%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                          |
| Starlight 8mm noIR filter lens           |   |   | 1   | 4.91       |   |   | https://www.aliexpress.com/item/1005012175557602.html?spm=a2g0o.cart.0.0.39f638daoQhvbA&mp=1&pdp_npi=6%40dis%21SGD%21SGD+6.94%21SGD+6.35%21%21SGD+6.35%21%21%21%402101528c17966637279041684e10e3%2112000057706932275%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                             |
| Male to Male jumper wires                |   |   | 1   | 1.52       |   |   | https://www.aliexpress.com/item/1005006205169394.html?spm=a2g0o.cart.0.0.39f638daoQhvbA&mp=1&pdp_npi=6%40dis%21SGD%21SGD+6.48%21SGD+1.97%21%21SGD+1.97%21%21%21%40210178d717966638580092134e0fd8%2112000036267230288%21ct%21SG%216710596671%21%211%210%21                                                                                                                                                                                                                                                                                                                                                                                                             |
| D42 F50 biconvex lens                    |   |   | 1   | 5.98       |   |   | https://www.aliexpress.com/item/1005012448335118.html?spm=a2g0o.productlist.main.1.64603a0epe8xJD&algo_pvid=74e9956b-79b8-4cd9-97d0-b6cd4ff85499&algo_exp_id=74e9956b-79b8-4cd9-97d0-b6cd4ff85499-0&pdp_ext_f=%7B%22order%22%3A%2266%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21SGD%2115.81%211.48%21%21%2177.79%217.30%21%400b14ce1917966647060001383e0f3d%2112000058428398590%21sea%21SG%216710596671%21X%211%210%21n_tag%3A-29910%3Bd%3A140a0226%3Bm03_new_user%3A-29895%3BpisId%3A5000000222015526&curPageLogUid=bisU2ehxSwml&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012448335118%7C_p_origin_prod%3A |
| Tax+Shipping                             |   |   |     | 13.28      |   |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Total                                    |   |   |     | 57.47      |   |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |







The extra biconvex lens is used to allow the device to be used as a mono NVG goggle so the eye can focus on the screen despite the enclosed distance. The main cover for all components would be 3d printed which is not in the BOM (Bill Of Materials). Hence, 3d printing material will be excluded in the BOM, and PLA will be used for the 3d compartment




![](images/Screenshot%202026-12-13%20202522.png)

This is the cover that is supposed to be placed on the main body (picture below), it is the same thickness at 3mm, so after all electronic components are assembled, then glue them shut (superglue or other strong adhesives). This is important to keep the electronics in and prevent external light from getting in which ruins the quality of the device.

![](Screenshot%202026-12-13%20202550.png)

This is the main body, it has a long rectangular hole to fit 2 USB-C plugs, that power thee ESP32, cameras, screen etc and the infrared lights that illuminate the dark since the camera still requires a light source which in this case is 850nm light. There is a raised bump inside to guide the screen to the perfect distance from the lens.

![](Screenshot%202026-12-13%20202609.png)

This is the frontal view, the outer tube is to contain the infrared lights, the rectangular 4mmx4mm hole is for the infrared light cables which is attached to the MT3608 step-up boost converter (5V to 12V) inside the main body. The internal tube is to prevent the exterior infrared lights from bouncing inside the outer tube which creates too much visual glare


3D model link (Onshape): https://cad.onshape.com/documents/4f80ab471cd900dc08c0740b/w/b20124748019e2b5f2f17948/e/fdd4750fc37ee1d332bd7cbc?renderMode=0&uiState=6b1e9ce717b07f3cd7043284



Things to take note:

-To reduce glare and lighting clutter in case outside light were to enter, use black filament to print or line the inside with black paper on the inside.
-Power source requires 2 USB-C cables 
-Make sure to test before gluing the device shut
-This is meant for people who have -6.00 myopia hence the D42 F50 lens, pls switch lens for different vision like D42 F38 for normal vision
-Filament is excluded from BOM as any PLA works e.g. BambuLab PLA Basic black (preferably black) (which I already own)



