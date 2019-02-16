To enable data transfer between the airlock mainframe (Raspberry Pi) and microcontrollers (Arduino), [inter-integrated circuits (I2C)](https://i2c.info/) is used as a communication protocol. This saves on wire space over alternatives like SPI and gives the Pi access and control over microcontrollers.

To transfer data, a standardized protocol is implemented as shown below:

|Action|Procedure|Priority|   Data   |
|------|---------|--------|----------|
| 0x01 |   0x05  |   0x00 |0x01089E74|

**Action**: Denotes the type of message.

**Procedure**: Identifies the procedure to be carried out, and the associated data

**Priority**: Flag to denote if the message is a high-priority message (0x00 is low; 0x01 is high)

**Data**: Any data that needs to accompany the procedure. Can be up to twenty-nine bytes.

### Future Iterations

#### Action Vs. Length
Because the action byte is generally irrelevant and can be foregone in favor of exclusively using procedure, it may be desirable to replace it with a length attribute which contains the number of bytes in the message. This may be useful for rapidity of message interpreting, and may identify errors in format.

#### Priority as High-Signed Bit
Rather than giving an entire 8 bits to priority, high-sign priority on onto a separate byte. This is highly space-efficient and frees up a byte, which may be desirable.