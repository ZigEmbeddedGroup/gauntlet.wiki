## Hardware

- Move measurement circuitry from main board to test cards.
  - RP2040
- Replace bus with USB-C
  - easy for people to get started
  - No limitations on host selection
  - Great for debugging, getting e2e figured out
  - maybe usbc hub backplane?
- Look at other form factors than Eurocard, such as E1.
  - Start with cheap 1U rack, what would it take to have slots for cards
    - 3d printing
    - off the shelf options
  - compute blade from raspi
- First test card targets RP2350, using RP2040 as the DAQ (it's cheap).
  - make sure to break out debug for both

### Wireless

- Card could be faraday cage
  - Hopefully enough to isolate from host or any external home network  (needs
    testing).
- ESP for DAQ for wifi
- nrf for bluetooth

## Software

- Github checks API
- libusb bindings (in progress)
- test capabilities
- Ram images and cutting up tests

### Security

- DUT is isolated from host.
- Test capabilities
  - automated
    - USB isolated between host and DUT
  - manual
    - Allow usb connection for USB testing
    - Similarly, as DUTs get more complicated, DAQ can scale. Eg, ethernet.
      Ethernet can be communicated over USB.
