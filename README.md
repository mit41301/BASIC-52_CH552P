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

<img width="3009" height="2257" alt="20261222_164000" src="https://github.com/user-attachments/assets/63fcc2d3-6d97-4f6b-9b68-a05cd097c2e8" />

For programming under Windows 11 26H2, WCHISPTOOL is used. Select the chip CH552 from drop down menu. Load the HEX file. Press and HOLD the P3.6 button while powering up the board via USB Type-C connector and release it. Now we can download the HEX file into the FLASH.

<img width="4032" height="3024" alt="20261222_163918" src="https://github.com/user-attachments/assets/f7a01acf-5cd0-4798-a23e-2aff7451e490" />

After BASIC-52 programmed, connect the USB-TTL 5V to CH552P board 5V. GND to GND. Tx to Rx. Rx to Tx. Make sure the USB-TTL provides 3.3V logic level and NOT 5.0V. The jumper should be in 3.3V and not in 5V
```
P3.0/RX
P3.1/TX
```

<img width="3024" height="4032" alt="20261222_163804" src="https://github.com/user-attachments/assets/598c0c98-2587-465f-8928-36c7c0b7c5ff" />


Select the 9600 baud and add 5ms character delay and 50ms line delay in Tera Term.  

### Mandelbrot Set 12 MHz 3.3V 9600 baud

<img width="838" height="905" alt="CH552P_Mandel_12MHz_9600_3V3" src="https://github.com/user-attachments/assets/61928024-e66b-4064-8d72-8b5546cf78a1" />

## I2C and SFR WR/RD  

```
SDA	bit	P1.6    ; I2C serial data line.
SCL	bit	P1.5    ; I2C serial clock line.
```
