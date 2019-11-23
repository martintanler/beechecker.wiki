## What is BeeChecker?

BeeChecker is a client/server solution for beekeepers who would like to monitor their hives in an automatic manner by means of a different sensors. The core functionality is about monitoring the weight of the hive. In detail we provice a client written in python especially for a [Raspberry Pi](https://de.wikipedia.org/wiki/Raspberry_Pi) that comes with a setup module for configuration purposes and another module to send the measured data to [https://beechecker.tk](https://beechecker.tk).

On beechecker.tk the measurements are presented in tabular an graphical manner. Furthermore there can be set different kind of alarm message (mail and web push, respectively) in order to be informed as fast as possbile about critical changes (e.g. weight of a hive is less than x). 
