# Positive-Grid-Spark-NEO
Article about Spark NEO repair

Symptoms:
- While plugged into a charger, it indicated normal charging
- Recognized by the computer
- Does not turn on — blinks green once and turns off

## TEARDOWN

The earpads can be removed by carefully prying them off with a thin plastic tool. They pop off easily, but do this with caution to avoid damaging them.
<img height="600" alt="IMG_20260515_135640" src="https://github.com/user-attachments/assets/1a0f56d2-466d-4a41-8174-f4570c5f3d6f" />
In the left earpiece, there is the battery and a small PCB with the DAC and op-amp.
In the right earpiece, there is the MCU, charging circuit, and Bluetooth module.

<img height="600" alt="IMG_20260515_140650" src="https://github.com/user-attachments/assets/b3f5665e-a994-4b6f-bb2b-8047ec92ee09" />
<img height="600" alt="IMG_20260515_143013" src="https://github.com/user-attachments/assets/75c98688-b613-4e12-877b-463b5545c554" />
<img height="600" alt="IMG_20260515_141240" src="https://github.com/user-attachments/assets/22eee34f-e7de-41e5-bd55-161369957b81" />

Both earpieces are connected together with 11 wires! If the designers had moved the pairing button, op-amp, and DAC to the right earpiece and the charging circuit to the left, they would have needed only 5 wires. Positive Grid seems to like overcomplicating simple things.

## REPAIRING THE BROKEN BATTERY

The problem with this broken Spark NEO was the battery, which had swollen. Most likely because the user was using a charger with Power Delivery support.

Fortunately, the battery did not manage to damage the PCB.

<img height="600" alt="IMG_20260515_141734" src="https://github.com/user-attachments/assets/3580ca1d-0473-430f-a9e1-aa150ac3df3e" />
<img height="600"  alt="IMG_20260515_222005" src="https://github.com/user-attachments/assets/17714584-15ed-4946-80f9-889e155c807e" />

The battery inside the Spark NEO is an unbranded 113040 3.7V 1300mAh cell with its own protection PCB. The 113040 size is very hard to obtain, so I ordered a more common 103040 1200mAh replacement instead. You could also use a 123040 1500mAh battery, and it would fit, but there would be no free space left if the battery swelled again, risking permanent damage.

To check whether there was any additional damage and whether the Spark NEO still worked, I connected an 18650 cell directly using the GND and B+ pins, without connecting the NTC pin. The Spark NEO did not like that — after pressing the power button, it only flashed a red light once. That indicated the battery required the third NTC pin to operate properly.

Other 3-pin batteries I had also did not allow the Spark NEO to start, so I removed the small PCB from the original battery, desoldered the swollen cell, and soldered an 18650 battery as a temporary replacement cell before my 103040 will be shipped.

<img height="600"  alt="IMG_20260515_180213" src="https://github.com/user-attachments/assets/b37d55e9-dd42-47e1-bce4-44b2d19e1c4b" />

The Spark NEO started properly!
