I used RS485 as external protocol to avoid losses and have strong link.   
Internally comms are driven by simple UART port. UART sends **bytes as minimal unit**. You can make complex messages combining multiple bytes, but for simplicity i use a stronger protocol that i designed.

Controller MCU <-> UART  

# Protocol
A byte consists on 8 bits:  **0000 0000**  
- 1-3: represents

# Controller ask, ROV responses
ROV only send data to Controller when Controller wants, this is because link is half-duplex, so only one RS485 module is used for space and price optimizations.
This is a timing representation that keeps the response synced:

# Communications FAILSAFE
In case that thether cable fails. Comms will be off. When ROV loses comms for more than 10 seconds it will automatically emerge to surface and leds will be bliking fast to be more detectable.