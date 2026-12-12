# Particle cloud LED selector

Choose an LED in a browser and send the selection to a Particle device. The firmware registers a cloud function named `led` and maps incoming commands to three digital outputs.

## Components

- [Web control](index.html) provides orange, yellow and green options.
- [Particle firmware](led-control.ino) configures the output pins and handles each command.

## Integration notes

The original form and firmware disagree on the spelling of the orange command. Align that value before testing all three colours. Use a private configuration for the device connection and keep credentials out of public HTML.
