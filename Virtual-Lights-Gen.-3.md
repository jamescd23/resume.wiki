Virtual Lights 1 and Virtual Lights 2 were device emulation applications developed by another company. After acquisitions and mergers, I found these implementations to be too limited. Virtual Lights 3 was a project undertaken to overcome some limitations of the previous generation, specifically:
* Only 1 hardware set supported
* C++ GDI limitations make the simulation size very limited, on the order of a few dozen modules
* Devices had to be created and laid out manually.
This made debugging production problems troublesome and tedious. 

The simulation is loaded using a database - development or production. All modules are loaded into the simulation automatically, and organized into the same hierarchy the system is configured for. The specific type of module - make and model - are inferred from the database. Scanners are also optionally loaded into the model, reducing the need for yet another tool to simulate a system.

![image](https://github.com/jamescd23/resume/assets/5923964/f6b2d380-2dfa-4e20-ab75-7bdadd4bc1d1)

The underlying platform also serves as the next-generation operational simulators, small WinForm applications used to check for memory leaks and resource contention.

Virtual Lights 3 (VL3) was started on .NET 4.8 as a WPF application. Over time it transitioned to .NET 6 and .NET 8, exploiting new runtime and language features to keep the simulation performant. I started this platform in 2021, and continue as it's primary engineer today. Another engineer has taken over the front-end development.