I used RS485 as **transport layer** to avoid losses and have strong link. But comms are driven by simple UART port. UART sends bytes as minimal unit. You can make complex messages combining multiple bytes, but for simplicity i use a stronger protocol that i designed.  

# Protocol
A byte consists on 8 bits:  
0 0 0 0 0 0 0 0  
1 2 3 4 5 6 7 8  
- I use the first 3 bits to represent

# Controller ask, ROV responses
ROV only send data to Controller when Controller wants, this is because link is half-duplex, so only one RS485 module is used for space and price optimizations.
This is a timing representation that keeps the response synced:
