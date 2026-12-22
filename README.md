# BASIC-52 CH552P

If the supply voltage is 5.0V then we can use 24MHz internal oscillator of the CH552P chip. 

In the QT-PY CH552 board, the supply voltage to the CH552P is 3.3V only. Due to this, we can not operate at 24MHz.

The BASIC-52 code for CH55x operates at 24MHz and 19200 baud. But when using CH552P chip with 3.3V we have to reduce the maximum operating frequency. Since the baud rate can be easily changed to 9600 baud without changing any code, it is very easy to adopt 12MHz internal oscillator. 

In the source file XTALV: changed from 11.059200MHz to 12.000000MHz. So the system operates at 12MHz only instead of 24MHz.
```
	;
XTALV:	DB	128+8	; DEFAULT CRYSTAL VALUE
	DB	00H
	DB	00H
	DB	00H
	DB	00H
	DB	12H	    ; 12MHz from 11.059200MHz 
	;
```  
and actual frequency is set to 12MHz by  
```
	orl	a,#004H	;  Set MASK_SYS_CK_SEL = 110B(24MHz)
```

Similarly the baud rate is reduced to 9600 and there is no code change. 

The USB-TTL should be capable of 3.3V level since the CH552P operates with 3.3V power supply.

<img width="970" height="728" alt="5960-04" src="https://github.com/user-attachments/assets/37b4bdff-6b1f-49ce-8b1e-54575d097e25" />

For programming under Windows 11 26H2, WCHISPTOOL is used. Select the chip CH552 from drop down menu. Load the HEX file. Press and HOLD the P3.6 button while powering up the board via USB Type-C connector and release it. Now we can download the HEX file into the FLASH.

After BASIC-52 programmed, connect the USB-TTL 5V to CH552P board 5V. GND to GND. Tx to Rx. Rx to Tx. Make sure the USB-TTL provides 3.3V logic level and NOT 5.0V. The jumper should be in 3.3V and not in 5V
```
P3.0/RX
P3.1/TX
```

<img width="622" height="679" alt="usb-ttl" src="https://github.com/user-attachments/assets/14538250-6559-4284-8444-a40ec3bc91c0" />

Select the 9600 baud and add 5ms character delay and 50ms line delay in Tera Term.  

## I2C and SFR WR/RD  

```
SDA		bit	P1.6       ;I2C serial data line.
SCL		bit	P1.5       ;I2C serial clock line.
```
