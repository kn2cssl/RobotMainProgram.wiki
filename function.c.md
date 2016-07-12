# function.c

In this function we both receive new data from wireless board and send debug and monitoring data to it.This function is called in `ISR(PORTD_INT0_vect)` in **main.c** which is an external interrupt handler. It first gets the status of nRF24l01. nRF24l01 in robots operate in PRX mode. PRX stands for primary receiver. In this mode the most important bit in status register is **\_RX\_DR**.

When nRF24l01 receives a new packet of data it sets the \_RX\_DR and making an interrupt request by pulling down the IRQ line whcih is connected to pin 2 of PORTD. Then ISR\(PORTD\_INT0\_vect\) executes which calls wireless\_connection \( \).
    In wireless\_connection \(  \) we check  \_RX\_DR  bit and if it is set, get new packet -&gt;  `NRF24L01_Read_RX_Buf(spi_rx_buf, _Buffer_Size);`

> Warning : Reading status bit `_RX_DR`
> clears it which is necessary for next interrupt request from nRF24l01.

> TODO : Last if statement is not needed(?).

```c
inline void wireless_connection ( void )
{
 uint8_t status_L = NRF24L01_WriteReg(W_REGISTER | STATUSe, _TX_DS|_MAX_RT|_RX_DR);
 if((status_L & _RX_DR) == _RX_DR)
 {
 ioport_set_value(LED_WHITE, high);
 WIRLESS_TIMEOUT_TIMER = 0;
 wdt_reset();
 //! read payload through SPI,
 NRF24L01_Read_RX_Buf(spi_rx_buf, _Buffer_Size);
 free_wheel.wireless_timeout = false ;
 if(spi_rx_buf[0] == RobotID )
 {
 ioport_set_value(LED_RED, high);
 Robot.RID = spi_rx_buf[0];
 Robot.Vx_sp.byte[high] = spi_rx_buf[1];
 Robot.Vx_sp.byte[low] = spi_rx_buf[2];
 Robot.Vy_sp.byte[high] = spi_rx_buf[3];
 Robot.Vy_sp.byte[low] = spi_rx_buf[4];
 Robot.Wr_sp.byte[high] = spi_rx_buf[5];
 Robot.Wr_sp.byte[low] = spi_rx_buf[6];
 Robot.Vx.byte[high] = spi_rx_buf[7];
 Robot.Vx.byte[low] = spi_rx_buf[8];
 Robot.Vy.byte[high] = spi_rx_buf[9];
 Robot.Vy.byte[low] = spi_rx_buf[10];
 Robot.Wr.byte[high] = spi_rx_buf[11];
 Robot.Wr.byte[low] = spi_rx_buf[12];
 Robot.alpha.byte[high] = spi_rx_buf[13];
 Robot.alpha.byte[low] = spi_rx_buf[14];
 Robot.KICK = spi_rx_buf[15];
 Robot.CHIP = spi_rx_buf[16];
 /*Robot.SPIN*/Robot.orc_length = spi_rx_buf[17];//! test !!!!!!!!!!
 NRF24L01_Write_TX_Buf(spi_tx_buf, _Buffer_Size);
 signal_strength++;
 }

 }


 if ((status_L&_MAX_RT) == _MAX_RT)
 {
 NRF24L01_Flush_TX();
 }
}
```
