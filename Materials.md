# Material
  - Computer with two PCIe or one PCI and one PCIe ports to connect a firewire card and a parallel port card. The computer should run a recent version of Linux operating system (Ubuntu and Fedora have been used in the past). The processor of the computer should be relatively fast as the position of the LEDs is calculated online. A good graphic card will not hurt either.
  - Firewire 800 card that connects to PCIe port [Conrad 972130-62](http://www.conrad.de/ce/de/product/972130/3-Port-FireWire-400800-PCI-Express-Karte?ref=searchDetail) 60.99 Euro
  - Camera and lens 
    - For infrared tracking, all ordered from [Imaging source](http://www.theimagingsource.com/en_US/).
      - [DMK 23FM021](http://www.theimagingsource.com/en_US/products/cameras/firewire-cmos-ccd-mono/dmk23fm021) 349,00 Euro
      - [RICOH FL-HC0614-2M, 6mm F/1.4 2MEGA](http://www.ricoh.com/fa_security/lens/2m/) order from Imaging source, 159 Euro
      - Infrared filter (dark red), Schneider industrial quality, thread M30,5x0,5     91 Euro
    - For color tracking, all ordered from Imaging source
      - [DFK 23FM021](http://www.theimagingsource.com/en_US/products/cameras/firewire-cmos-ccd-color/dfk23fm021/) 349,00 Euro
      - [RICOH FL-HC0614-2M, 6mm F/1.4 2MEGA](http://www.ricoh.com/fa_security/lens/2m/) order from Imaging source, 159 Euro
  - Firewire 800 Camera cable 3 meter [Conrad 1082553-62](http://www.conrad.de/ce/de/product/1082553/FireWire-Anschlusskabel-1x-Firewire-800-Stecker-9pol-1x-Firewire-800-Stecker-9pol-3-m-Transparent-Delock?ref=searchDetail) 16.29 Euro
  - Parallel port card to connect to the PCIe port. [StarTech PCI express Parallel Adapter Card](https://www.amazon.de/StarTech-com-PEX1P-Express-Profile-Parallel/dp/B00SL67U0S/ref=sr_1_1?ie=UTF8&qid=1479823723&sr=8-1&keywords=startech+1+port+PCI+express+parallel+adapter+card). 35 Euro. This card output ttl pulses 3.5 V and works with the OXPCIe952 chip. Not all PCIe parallel port cards will work so you might want to stick to this one. I will test this [one](https://www.conrad.de/de/1-2-port-serielleparallele-steckkarte-pcie-digitus-ds-30040-2-1020903.html?insert=62) from Conrad.
Alternatively, parallel port that connect to PCI ports [Conrad 972207 - 62 ](https://www.conrad.de/de/1-port-parallele-steckkarte-pci-972207.html) 25.99 Euro. This output ttl pulses of 5 V.
  - Parallel port cable [Conrad 972302 - 62](https://www.conrad.de/de/seriell-parallel-verlaengerungskabel-1x-d-sub-stecker-25pol-1x-d-sub-buchse-25pol-450-m-grau-digitus-972302.html) 17.69 Euro

# Install the hardware
  - Install Ubuntu or Fedora on the computer and perform and update.
  - Shutdown your computer, unplug all the cables including the power cable from the computer.
  - Put a firewire card into a PCIe or PCI slot. 
  - Put the parallel port into a PCIe or PCI slot.
  - Close the computer casing.
  - Connect the camera to the firewire card with the firewire cable.
  - Connect the parallel port cable to the parallel port.
  - Reconnect all the cables to your computer.
  - Boot the computer