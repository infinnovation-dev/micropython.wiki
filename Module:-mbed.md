The mbed module contains python equivalents of functions and classes in the mbed API.

## Functions

### wait_ms(_ms_)
Delay for the given number of milliseconds

### wait_us(_us_)
Delay for the given number of microseconds


## Classes
### _d_ = DigitalOut(_pin_)
A GPIO output pin

#### _d_.write(_value_)
Set the pin output (1 or 0)

#### _value_ = _d_.read()
Read the value last written

#### _b_ = _d_.is_connected()

### _d_ = DigitalIn(_pin_[, _pinmode_])
#### _v_ = _d_.read()
#### _d_.mode(_pinmode_)
#### _b_ = _d_.is_connected()


### _s_ = Serial(_txpin_, _rxpin_)
#### _s_.baud(_baudrate_)
#### _s_.format(_bits_, _parity_, _stop_bits_)
#### _b_ = _s_.readable()
#### _b_ = _s_.writeable()
#### _s_.send_break()
#### _s_.putc(_char_)
#### _s_.puts(_string_)
#### _c_ = _s_.getc()