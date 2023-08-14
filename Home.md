Welcome to the Eridevices_LED_Driver wiki!
# Class Eridevices_LED_Driver

The `Eridevices_LED_Driver` class provides an interface to control an LED driver on an Arduino platform. It allows control of multiple LED outputs and provides methods for operations such as configuration, shifting, and releasing.

## Constructor

### `Eridevices_LED_Driver(sdi, clk, le, oe)`

Creates an instance of the LED driver.

- `sdi`: Data pin.
- `clk`: Clock pin.
- `le`: Latch enable pin.
- `oe`: Output enable pin.
- `MAX_OUTPUTS`: Maximum number of outputs.

## Methods

### `get_number_outputs()`

Gets the configured maximum number of outputs.

### `set_initial_bit(bit_state)`

Configures the initial bit for shifting.

- `bit_state`: Initial bit state.

### `set_shift_driver(pin_state, cycles, release)`

Performs bit shifting on the LED driver.

- `pin_state`: Pin state for shifting.
- `cycles`: Number of shifting cycles.
- `release`: Release indicator at the end of shifting.

### `release_shift()`

Releases the bit shifting.

### `set_channel(channel)`

Configures the specific channel of the LED driver.

- `channel`: Channel to configure.

### `clear_buffer()`

Clears the LED driver buffer.

## Usage for Arduino

```cpp
#include <Eridevices_LED_Driver.h>
#define SDI 2
#define CLK 3
#define LE  4
#define OE  5
#define MAX_OUTPUTS 16
// Create an instance of the LED driver
Eridevices_LED_Driver<uint8_t, MAX_OUTPUTS> ledDriver(SDI, CLK, LE, OE);

void setup ()
{

}
void loop ()
{
   // Configure a specific channel
   ledDriver.set_channel(1);
   delay(1000);
   // Clear the buffer
   ledDriver.clear_buffer();
   delay(1000);
}
