https://www.facebook.com/tom.gwilym/videos/pcb.895701387470536/10218940060989161/?type=3&theater&ifg=1

# Troubleshooting Issues

## Dome Rotation or Shutter Toggle Switch Operates in Small Busrsts

**EEPROM (settings) may be corrupted**.

The firmware should rotate the dome at least one full rotation or fully open/close the shutter with a single press of the rocker switch in either direction. If it does not do so, this may indicate that the settings are corrupted and that the firmware thinks you have a very tiny dome!

An example of this condition can be seen on the [Facebook page of a NexDome user][intermittent-rotation].

### Details

This condition has been observed when V3 firmware has been used, then downgraded to V2 firmware, then up to V3 again. V3 firmware attempts to validate the settings by writing a 'fingerprint' but in the scenario described, this appears to not always work, leaving the settings corrupted and causing erratic operation.

### Fix

#### Using Firmware Commands

If you have a terminal emulator, such as PuTTY, Hyperterm, the Arduino IDE Serial Monitor or equivalent, you can connect to the rotator and shutter units and reset the settings to factory defaults. Serial parameters are: 115200 baud, no parity, 8 data bits, 1 stop bit (115200-N-8-1). Issue the following commands and power-cycle the unit:

Rotator:
  `@ZDR`
  `@ZWR`

Shutter:
  `@ZDS`
  `@ZWS`

Then power-cycle the device and it should boot up with factory defaults.

Note: if the wireless link to the shutter is not working, then shutter commands will not work and you'll need to use a different procedure described below.

#### Using a Special Firmware Image to Clear the EEPROM Persistent Settings

If the wireless shutter connection is not working or the firmware is for any reason not responding to commands, then you can use a special firmware image to erase the persistent settings from EEPROM and return the devices to factory defaults.

The special diagnostic formware can be downloaded from: https://github.com/nexdome/EEClear/releases/latest

1. Download the `TA.NexDome.EraseSettings.hex` firmware image from the [Github repository][eeclear], and drop it into the `C:\NexDome-Firmware` directory.
2. Open the ASCOM driver (but do not connect) and open the settings page. You can reach this page by using the `Setup` button in the driver's status display.
3. Click `Update Firmware` to start the firmware update utility.
4. You should now see the `TA.NexDome.EraseSettings.hex` file offered as an available firmware image. Upload this image to both the shutter and rotator board and make sure you see the "Successful" message in each case. The firmware has immediate effect and the EEPROM will be erased in under a second.
5. You can then immediately re-upload the rotator and shutter images to the respective boards, which will have been reset to factory defaults.

## Motor Stops Unexpectedly and Makes a Buzzing Sound

This condition is known as a motor stall and is generally a mechanical or electrical issue. Although the sound can be very unpleasant, stalling is not usually harmful to the motor but the condition does need to be investigated and resolved or the dome may not operate correctly.

### Details

Stalling can occur when the motor cannot produce enough torque to overcome mechanical forces acting against it. Possible causes are:
  - The motor has insufficient current or voltage
  - The motor is being driven too fast or accelerating too quickly
  - Mechanical issues such as exessive friction or binding or moving parts
  - The stepper drive module is configured incorrectly.

Sometimes, stalling can be mitigated by changing motor maximum speeds and acceleration curves.

The default settings are suitable for a typical dome that has been installed correctly. You can adjust the motor speeds and acceleration curves to compensate for some adverse conditions, or if you are controlling a third party structure that requires different settings.

If you need to decrease motor speed or increase acceleration ramp time, then that is potentially a sign of mechanical issues and you should check your installation to make sure there are no unnecessary or excessive forces hindering operation of the moving parts.

### Actions

- Check that power supply volts (rotator) and battery volts (shutter) are with specifications.
  - The shutter should be tested with the battery at full charge: about 14 volts. The battery is fully discharged at 11 volts and operation below that threshold is known to cause stalling issues.
  - The rotator power supply should maintain 12 volts when the motor is running and particularly during the first few moments as the motor begins to accelerate. If the supply voltage dips significantly during motor start-up, then the power supply may be faulty or inadequate.
- Check that DIP switches on the stepper driver module are set according to factory defaults.
- Try _increasing_ the acceleration ramp time (Setup dialog)
- Try _decreasing_ the motor maximum speed (setup dialog)

## Dome or Shutter Moves in the Wrong Direction

This can occur due to variations in how the motors are wired. There are many ways to wire stepper motors and none of them are harmful to the electronics. if the motor wires are not corrected to the correct terminals on the stepper motor drive module. This has been found to be the case in some units. We have seen instancesThere can be variation in the wire colours when the stepper motors are made

### Actions

Pull out the green 4-way connector where the motor wires enter the stepper drive module. The connector will come out with the wires still attached. Make sure the power is off before connecting or disconnecting any wires or connectors.

We suggest wiring from left to right: Black-Green-Red-Blue. This is the normal wiring for units delivered from the factory. If this still doesn't resolve your issue, then you should probably contact NexDome for advice.

Re-plug the connector and re-test. The dome should rotate such that azimuth increases clockwise.

Note: if there is inconsistent operation when controlled by software vs. the toggle switch, then the toggle switch wires might be reversed. You can either reverse the order of the wires at the X4 terminal block, or pop the switch out of the enclosure, rotate it 180 degrees and snap it back in.




[eeclear]: https://github.com/nexdome/EEClear/releases/latest "Erase Persistent Settings firmware downloads"
[intermittent-rotation]: https://www.facebook.com/tom.gwilym/videos/pcb.895701387470536/10218940060989161/?type=3&theater&ifg=1 "Video of incorrect rocker switch operation"