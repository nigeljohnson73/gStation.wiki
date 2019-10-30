So this project started in October 2019. I wanted something to control the heat and light for a succulent germination station I wanted to build and something that would allow me to control day length seasonally. I initially started with a thermostatic bed heater with a dodgy temperature sensor and a timer for the lights. But flowers need variation in both heat and light in order to flower. A Raspberry Pi was needed to control 2 solid-state relays and read a temperature... easy... or at least I thought it was.

Trying to find a reliable solid-state relay (SSR) was really tricky. I'm not great at mains electric, in fact, I'm not that great at any electrical stuff but mains electric has more potential to kill or maim, and during the early stages of this project, I did test the RCD capability of my house a couple of times. The big heavy-duty ones I wanted were expensive unless you got a knock-off so I eventually found a lower-powered one that would run the lights and heater I already had. It was also dual-channel and easily connectable to the raspberry pi.

![Solid state relay](https://images-na.ssl-images-amazon.com/images/I/41l72tV7POL._AC_.jpg)

For temperature sensing, I initially went for the joint humidity/temperature sensor that everyone uses... The DHT22. 

![The DHT22](https://howtomechatronics.com/wp-content/uploads/2016/01/DHT11-DDHT22-Working-Principle.png)

It is advertised as a fast and accurate sensor and in hindsight, it would probably have been fast enough. But another issue arose: for hydroponics, you control the temperature of the root zone, which means you control the temperature of the water in your reservoir and the DHT22 is not waterproof. Meh, who needs humidity sensing anyway so the DS18B20 it was then as it comes in a neat waterproof housing.

![The DS18B20](https://components101.com/sites/default/files/component_pin/DS18B20-Pinout.png) 

So the first attempt at wiring everything up after prototyping looked a bit messy, but it did work... Gotta love the gratuitous use of gaffer tape.

[[https://github.com/nigeljohnson73/gStation/blob/master/res/Version_1.jpg|Version 1 of the wiring spaghetti and solder party]]

I built a couple of custom PCBs, one to handle the 5v side and another to do the 'hot' 240v side. This was way tidier and no excessive heat was detected (although I was only pulling about 150 watts altogether).

[[https://github.com/nigeljohnson73/gStation/blob/master/res/Version_2.jpg|Version 2 of the wiring]]

[[https://github.com/nigeljohnson73/gStation/blob/master/res/Version_2_flir.jpg|Version 2 of the wiring, checking the infrared]]

Finally, version 3, a combined board and some 3D printed parts led to this. 

[[https://github.com/nigeljohnson73/gStation/blob/master/res/Version_3.jpg|Version 3 of the wiring]]

I had hoped the exposed wiring would have been way cooler than it actually is. But making all the wires ferruled for safety meant that it took me 2 days to assemble everything, so if I wanted to offer a kit, then it would be expensive, and if I wanted to do the assembly... it would be astronomically expensive. Version 4 would just be a fully covered box.

