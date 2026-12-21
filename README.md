# Walking Pad Remote Codes (433 MHz)

This repository holds captured 433 MHz remote codes for a walking treadmill, decoded from raw RF with rtl_433. The goal is to send the same button presses from a device other than the original remote, such as a Flipper Zero, a Broadlink hub, or an ESP32.

## Hardware

The walking pad is labeled as manufacturer **ABONOW** on the unit, but the FCC or box text reads **Shenzen Lijiujia Sports**. The model number on the unit is **3000W**, while the manufacturer's website lists it as **3020**. If you have a different unit, check the label before assuming these codes apply.

I can't guarantee these codes will work on your walking pad. Remotes from the same manufacturer often share a protocol but use different device IDs, so a mismatch is possible.

## Capture Equipment

I used an RTL-SDR dongle bought from Amazon. Most of the inexpensive RTL-SDR units will work for receiving and decoding signals. You only need one if you want to capture codes yourself. If you only want to use these files, you don't need any hardware.

## Software

Captures were made with [rtl_433](https://github.com/merbanan/rtl_433) by merbanan, which decodes many 433 MHz protocols. Full credit goes to that project.

Each capture was recorded with:

```
rtl_433 -f 433920000 -s 250000 -S unknown
```

The raw files are saved as `.cu8`, which is unsigned 8-bit IQ data at 250 kS/s.

## Repository Layout

Each button has its own folder. Every folder contains:

- **Two `.cu8` files** recorded from separate presses of the same button. Use them to compare and confirm the code is consistent.
- **One `.sub` file** in Flipper Zero RAW format, ready to send from the device.

## Decoded Frames

Each complete burst is 24 bits. The first 20 bits are the same for every button, which suggests they encode the device ID. The last 4 bits identify the button.

| Button | Frame (24 bit)             | Last 4 bits |
|--------|----------------------------|-------------|
| Start  | `100000110011110100000001` | `0001`      |
| Stop   | `100000110011110100000100` | `0100`      |
| +      | `100000110011110100001000` | `1000`      |
| M      | `100000110011110100001010` | `1010`      |
| -      | `100000110011110100001110` | `1110`      |

These frames come from my own decoding of the captures and haven't been verified with a commercial receiver. Run the `.cu8` files through rtl_433 to confirm them yourself.

## Using the .sub Files

The `.sub` files are formatted for the [Flipper Zero](https://flipperzero.one/):

1. Copy the file to the `subghz` folder on the microSD card.
2. Open the Sub-GHz app, go to **Saved**, and select the file.
3. Press **Send**.

If the walking pad doesn't respond, press Send a few times. Some remotes need the frame repeated before the receiver reacts.

## Sending Commands Another Way

If you want to automate the walking pad, consider one of these options:

- **Broadlink RM Pro+ or RM4 Pro** can learn and replay 433 MHz codes. Check the model's specs, since not every Broadlink hub supports RF.
- **ESP8266 or ESP32 with a 433 MHz transmitter module** gives you full control over timing. This takes more work, but it can be wired into MQTT and Home Assistant.
- **MQTT and Home Assistant** can tie the commands into automations. The rtl_433 project has MQTT output built in, so it's a good place to start.

The rtl_433 GitHub repository and its documentation are the best place to research these options.

## Notes

- Only transmit to devices you own or have permission to control. Sending 433 MHz signals to someone else's equipment can be illegal in many places.
- Rolling-code devices won't work with replayed captures. These codes are fixed, so they will replay, but that also means anyone who records them can replay them.
- Keep your transmit power low, and follow your local regulations for 433 MHz.
