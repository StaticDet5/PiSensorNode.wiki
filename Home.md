Welcome to the PiSensorNode wiki!  There's a project log at [Hackaday.io](https://hackaday.io/project/9754-raspberry-pi-sensor-network)

The goal of this project is to create a scalable, extensible sensor network based primarily (or wholly) on a the Raspberry Pi.  Ultimately, I would like lay-people to be able to take a Pi, attach a couple of sensors to it, pop in the SD card, and have it running in just a few minutes (while still allowing the more experienced techies to modify it).  This is going to require good documentation, attention to auto-configuration, input validation, and graceful handling of exemptions (stuff that I'm not great at).

I'm not a computer programmer or an electrical engineer.  I'm a geek that likes to build things (and take things apart, sometimes catastrophically).  If you've got suggestions, I'd love to hear them.

Currently, the sensors that are really being paid attention to are the I2C sensors (BMP180 Thermal/Pressure sensors and ADXL345 Acceleration/G-Force sensors are currently supported).  I was working on DS18B20 thermal sensors because you can add a huge number to a Pi, but hit some snags on integration.  That's going to be shelved for a bit, and I'll probably concentrate on rewriting and integrating my network monitor project ([PiNetworkMonitor](https://github.com/StaticDet5/DET5PiNetworkMonitor)) to this project.
