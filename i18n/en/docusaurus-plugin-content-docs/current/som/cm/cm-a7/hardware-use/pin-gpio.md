---
sidebar_position: 10
doc_kind: page
---

# 40-Pin GPIO Interface

The Radxa CM-A7 development kit consists of the CM-A7 and the Raspberry Pi CM5 IO Board. Connect peripherals through the carrier board's 40-Pin GPIO header.

## Interface Location

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-dev-kit-40-pin-gpio.webp" alt="40-Pin GPIO header location on the Radxa CM-A7 development kit" style={{width: '75%', maxWidth: '1200px'}} />
</div>

## GPIO Functions

With the Radxa CM-A7 installed on the Raspberry Pi CM5 IO Board, you can connect peripherals through the carrier board’s 40-Pin GPIO header, which supports UART, I2C, SPI, PWM, and other functions.

<div className='gpio_style' style={{ overflow: 'auto' }}>

|      Function2       | Function1 |               Pin#               |              Pin#               | Function1 |     Function2      |
| :------------------: | :-------: | :------------------------------: | :-----------------------------: | :-------: | :----------------: |
|                      |   3.3 V   | <div className='yellow'>1</div>  |  <div className='red'>2</div>   |    5 V    |                    |
|       TWI2-SDA       |   PD17    |  <div className='green'>3</div>  |  <div className='red'>4</div>   |    5 V    |                    |
|       TWI2-SCL       |   PD16    |  <div className='green'>5</div>  | <div className='black'>6</div>  |    GND    |                    |
|        PWM1-1        |    PG0    |  <div className='green'>7</div>  | <div className='green'>8</div>  |    PB9    |      UART0-TX      |
|                      |    GND    |  <div className='black'>9</div>  | <div className='green'>10</div> |   PB10    |      UART0-RX      |
|      S-SPI0-CLK      |    PM1    | <div className='green'>11</div>  | <div className='green'>12</div> |   PG11    |     I2S1-BCLK      |
|     S-SPI0-MOSI      |    PM2    | <div className='green'>13</div>  | <div className='black'>14</div> |    GND    |                    |
|     S-SPI0-MISO      |    PM3    | <div className='green'>15</div>  | <div className='green'>16</div> |    PM0    |     S-SPI0-CS0     |
|                      |   3.3 V   | <div className='yellow'>17</div> | <div className='green'>18</div> |    PG3    |       PWM1-4       |
|      SPI1-MOSI       |   PD12    | <div className='green'>19</div>  | <div className='black'>20</div> |    GND    |                    |
|      SPI1-MISO       |   PD13    | <div className='green'>21</div>  | <div className='green'>22</div> |    PG2    |       PWM1-3       |
|       SPI1-CLK       |   PD11    | <div className='green'>23</div>  | <div className='green'>24</div> |   PD10    |      SPI1-CS0      |
|                      |    GND    | <div className='black'>25</div>  | <div className='green'>26</div> |   PD15    |      SPI1-CS1      |
|       TWI4-SDA       |   PE11    |  <div className='blue'>27</div>  | <div className='blue'>28</div>  |   PE10    |      TWI4-SCL      |
| UART1-RTS / TWI0-SCL |    PG8    | <div className='green'>29</div>  | <div className='black'>30</div> |    GND    |                    |
| UART1-CTS / TWI0-SDA |    PG9    | <div className='green'>31</div>  | <div className='green'>32</div> |    PG6    |      UART1-TX      |
|       UART1-RX       |    PG7    | <div className='green'>33</div>  | <div className='black'>34</div> |    GND    |                    |
|      I2S1-LRCK       |   PG12    | <div className='green'>35</div>  | <div className='green'>36</div> |   PG10    |     I2S1-MCLK      |
|        PWM1-2        |    PG1    | <div className='green'>37</div>  | <div className='green'>38</div> |   PG14    | I2S1-DIN0 / DOUBT1 |
|                      |    GND    | <div className='black'>39</div>  | <div className='green'>40</div> |   PG13    | I2S1-DOUBT0 / DIN1 |

</div>
