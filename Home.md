Welcome to the ioBroker.lorawan wiki!
# Iobroker LoraWan Adapter wiki


The adapter communicates bidirectionally with LoraWan devices via LoRaWAN Network Server via MQTT protocol. “The Thinks Network” and “Chirpstack” are supported now, more could follow later. Adapter was created in collaboration with Joerg Froehner

Github Link:

[Githup page: ioBroker.lorawan adapter](https://github.com/benahrdt/iobroker.lorawan)

Important NOTE:
The LoraWan adapter in no way limits the use of LoraWan. In addition to the legal limitations, which vary nationally, there are also other limitations on the use of LoraWan. It is the user's responsibility to obtain knowledge of this and to adhere to it.
The current versions of the regulations apply and the following is for reference only:
For the European EU 863-870MHz ISM Band the specification limits the duty cycle to 1% for data.
It is the user's responsibility to acquire and observe the terms "LoRaWAN data rate, spreading factor, and application packet sizes" in connection with the duty cycle.
When using TheThingsNetwork (TTN), additional terms and conditions apply that, regulate the use of LoraWan (Fair use Policy). The current version of these provisions applies here, only excerpts of it here:
•	An average of 30 seconds uplink time on air, per 24 hours, per device.
•	At most 10 downlink messages per 24 hours, including the ACKs for confirmed uplinks.
A good goal is to keep the application payload under 12 bytes, and the interval between messages at least several minutes.
Source:
[fair-use-policy-explained](/https://www.thethingsnetwork.org/forum/t/fair-use-policy-explained/1300)


# MIT License

Copyright (c) 2024 BenAhrdt bsahrdt@gmail.com Copyright (c) 2024 Joerg Froehner LoraWan@hafenmeister.com

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# DISCLAIMER
The rights of the trademarks and company names, remain with their owners and have no relation to this adapter. The fairuse policy must continue to be adhered to by the operator of the adapter. If this repository is forked, it must be cited as the source.

LoRa® is a registered trademark or service mark of Semtech Corporation or its affilantes.

LoRaWAN® is a licensed mark.

# Advertising
Manufacturers and products are named on these pages. There was no compensation for the mention; as a precaution, these pages are marked as advertising.

