# Background
Scuderia Tor Vergata is the official Formula SAE Team of the University of Rome Tor Vergata, based in Rome, Italy.

Founded in 2006, over the years Scuderia has been run by hundreds of students with one common goal, that of sharing and applying the technical and theoretical knowledge learned during their studies in a challenging project.

A total of more than 6 Formula SAE prototypes designed and fabricated, which participated in more than 10 Formula SAE events across Europe.

# Electronic design

The BSPD is a non-programmable circuit which is embedded in the Security System of the vehicle.
This board is used to open the shutdown circuit when hard breaking occurs for more than 500 millisecond while pedal position is over 10% of idle.

The BSPD's purpose is to ensure the safety of the pilot during the driving sessions. This is calculated by comparing the force applied to the brake pedal as well as the throttle body opening. When more than 10% of idle position of throttle body is open the BSPD will open the shutdown circuit and shut down the electronic system of vehicle. The BSPD gets supplied directly from LVMS (Low Voltage Master Switch).

![bspd_1](https://user-images.githubusercontent.com/50072953/168787047-328a5703-aa36-4c39-b73d-310e40534aa7.png)

Both brake and position sensor have conditioning circuit in order to set the trigger correctly. Brake sensor can measure up to 250 bar into brake system of vehicle. Position sensor is doubly redundant so that it can work also in case of failure.

# PCB design with JLCPCB

JLCPCB (https://jlcpcb.com/) is a company that focuses in prototyping PCBs and SMT assembly. JLCPCB guarantees quality, high precision, and fast board production, which was the primary reason we selected this company for the PCB production.

JLCPCB's website (https://jlcpcb.com/) offers a service that allows users to upload the Gerber file required for manufacturing, after which, there are numerous configurations that can be managed to meet the needs of the user, such as layers, delivery format, pcb color, and so on.

One of their standout features is that users can include a pcb stencil in their order and configure it on the website (https://jlcpcb.com/).

![WhatsApp Image 2022-05-16 at 10 43 49](https://user-images.githubusercontent.com/50072953/168793372-dab999ac-2059-4eb1-b3c9-0c585f6ea69a.jpeg)

Thanks to JLCPCB who made the PCBs for us. They also provide us a stencil for SMT device that help us to solder the PCB correctly.