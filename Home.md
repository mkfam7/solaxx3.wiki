# Welcome to the solaxx3 wiki!

Has it ever happened that your Internet connection was down and you could no longer monitor your solar panels production? Then, read on. This is a story of how you can have a similar experience from a locally connected system that you can build yourself.



**This is a dashboard you can have too, and in a very short time. If you are interested, read on.**  

![Solax dashboard](https://github.com/mkfam7/solaxx3/blob/main/images/solax_dashboard.png)

## Prerequisites 
* A computer (preferably with a Linux OS installed)
* Solax X3 inverter (this setup has been tested with a Solax X3 G4)
* Modbus RS-485 serial adapter/interface
* [Modbus cable](https://github.com/mkfam7/solaxx3/blob/main/diagrams/rs485_cable.png) according to User's Manual.
* python version >= 3.8
* Python module from this [repo](https://github.com/mkfam7/solaxx3)  
* [mariadb database](https://mariadb.org/)
* [grafana](https://grafana.com/)

## Installation steps  
1. Create a Modbus cable according to [instructions](https://github.com/mkfam7/solaxx3/blob/main/diagrams/rs485_cable.png).
2. Connect the inverter and the computer with the RS-486 interface/adapter with the above mentioned cable.
3. Install the python package
```
pip install solaxx3
```
4. [Install the database server]()
5. Install the collector script
6. Install grafana
7. Import the grafana dashboard

## Inspecting the final results  

In Progress...