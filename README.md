# Particle cloud LED selector

Choose an LED in a browser and send the selection to a Particle device. The firmware registers a cloud function named `led` and maps incoming commands to three digital outputs.

## Components

- [Web control](index.html) provides orange, yellow and green options.
- [Particle firmware](led-control.ino) configures the output pins and handles each command.

## Integration notes

The original form and firmware disagree on the spelling of the orange command. Align that value before testing all three colours. The form uses the original direct Particle POST flow with placeholders for the device ID and token. For a local test, substitute your own values in a private copy outside the repository. Never publish the populated copy. For a hosted interface, keep credentials on the server.
