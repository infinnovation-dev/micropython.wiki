The mbed module contains python equivalents of functions and classes in the mbed API.

## Functions

### wait_ms(_ms_)
Delay for the given number of milliseconds

### wait_us(_us_)
Delay for the given number of microseconds


## Classes
### _do_ = DigitalOut(_pin_)
A GPIO output pin

#### _do_.write(_value_)
Set the pin output (1 or 0)

#### _value_ = _do_.read()
Read the value last written

### _di_ = DigitalIn(_pin_)
