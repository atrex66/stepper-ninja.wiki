Welcome to the stepper-ninja wiki!

The stepper-ninja goal, is to give you a solution to replace the Linuxcnc printer port
step generation to a fast and flexible alternative. In the current state of the project
you can configure the stepper ninja to give you step generators, encoder counters, digital
inputs/outputs and PWM generator, for use with a cheap printer port reakout board. 
The stepper-ninja uses UDP communication over ethernet using either WizNet W5100S or W5500 chip,
with packet loss detection and data integrity checks, settable timeout, and immediate turn off step generators,
outputs and the PWM generator if one of the safety functions is signaling error. If you connect the io-ready-in
and the io-ready-out signal to the E-Stop loop, when communication is not stable the Linuxcnc switching to E-Stop
state. 
You can connect 4 instances of same configured stepper ninja to the HAL driver, when loading the hal
driver in your hal file like this: **loadrt stepgen-ninja ip_address="192.168.0.177:8888;192.168.0.178:8889"**
following the **"ip:port;ip:port;ip:port;ip:port"** schema.
