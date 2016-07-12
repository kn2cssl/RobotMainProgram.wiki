# function.h


Libraries which are used in **function.c** :

```c
#include <asf.h>
#include "init.h"
#include "nrf24l01.h"
#include "controller.h"
```
Task of each function :

1. ```data_transmission``` : Sends some data to nRF24l01

2. ```fpga_connection``` :Sends/Receives data to/from FPGA

3. ```wireless_connection```:Receives data from nRF24l01

4. ```data_packing```:Packs data that will be sent to FPGA

5. ```data_unpacking```:Unpacks data that has received from FPGA

6. ```free_wheel_function```: Orders wheels to be free in emergency or intentional cases

7. ```Timer_on```: Resets TCE0_CNT and TCE1_CNT to 0

8. ```Timer_show```: Saves TCE0_CNT and TCE1_CNT values in cycle_time_us and cycle_time_s variables

9. ```read_all_adc```: Simply reads all ADC values, eliminate offset from them.Then converts them to voltage.

10. ```battery_voltage_update```: ...

11. ```every_250ms```: It is a interrupt handler which is executed every 250 ms. It is used for system monitoring .

12. ```boost_buck_manager```: It manages the kick board.

13. ```motors_current_check```: ...


```c
void data_transmission ( void ) ;  
void fpga_connection ( void ) ;
void wireless_connection ( void ) ;
void data_packing ( void ) ;
void data_unpacking ( void ) ;
void free_wheel_function ( void ) ;
void Timer_on (void) ;
void Timer_show (void) ;
void read_all_adc(void);
void battery_voltage_update(void);
void every_250ms(void);
void boost_buck_manager(void);
void motors_current_check(void);
```
Some definitions:

```c
#define high 1
#define	low	 0

#define KICK_TIME_LIMIT 300//! What should it be??
#define CHIP_TIME_LIMIT 300//! What should it be??
#define MAX_CHARGING_TIME 7000//! 7 seconds
#define BOOST_BUCK_TIMER TCF0_CNT
#define WIRLESS_TIMEOUT_TIMER RTC.CNT
```

### Data_Flow
This enum variable controls the sequence of functions' execution in the main function.

```c
enum Data_Flow {new_wireless_data , new_jyro_data , new_controller_loop , packing_data , communication , unpacking_data , other_programs };
```
### HL, FHL and Robot_Data
HL and FHL are two new defined types. They are very useful when we want send or receive a 16-bit length variable through a 8-bit length protocol.
Robot_Data contains all data which describe the status of a robot.

```c
typedef union High_Low{
	uint8_t byte[2] ;
	int16_t full ;
} HL;

typedef union Float_High_Low{
	uint8_t byte[2] ;
	float full ;
} FHL;

struct Robot_Data
{
	//! Wireless data
	uint8_t RID;
	HL Vx_sp ;
	HL Vy_sp ;
	HL Wr_sp ;
	HL Vx ;
	HL Vy ;
	HL Wr ;
	HL alpha ;
	uint8_t KICK;
	uint8_t CHIP;
	uint8_t SPIN;
	uint8_t ASK;
	
	//! GYRO data
	uint8_t GVxh;
	uint8_t GVxl;
	uint8_t GVyh;
	uint8_t GVyl;
	uint8_t GWh;
	uint8_t GWl;
	
	//! Wheels' speed setpoint
	HL W0_sp	;
	HL W1_sp	;
	HL W2_sp	;
	HL W3_sp	;
	
	uint8_t orc_length;
	
	//Wheels' speed
	HL W0	;
	HL W1	;
	HL W2	;
	HL W3	;
	
	//motors fault
	uint16_t W0_warning	;
	uint16_t W1_warning	;
	uint16_t W2_warning	;
	uint16_t W3_warning	;
	
	//! Motors' current
	FHL I0;
	FHL I1;
	FHL I2;
	FHL I3;
	
	//! MCU's temperature
	HL MCU_temperature;
	
	//! Battery voltage
	FHL bat_v;
	HL  batx1000;
	
	//! Spin_back's speed setpoint
	int8_t SB_sp	;
	
	//! Spin_back's speed
	HL SB	;
	
	//! wireless signal_strength
	uint8_t ss;
	//! wireless_reset_counter
	uint8_t wrc; 
	
	//! SPARTAN3 & Atxmega64 signal_strength
	//! Number of sent packet from Atxmega64 to SPARTAN3
	uint8_t nsp;
	//! Number of received packet from SPARTAN3 
	uint8_t nrp;
	
	// Charging time of boost circuit
	uint16_t ct;
	
};
```
Address, buffers and counter for connection between Atxmega64 and FPGA and also between ATxmega64 and nRF24l01.

```c
//! FPGA connection variables
extern uint8_t send_packet[40];
extern uint8_t receive_packet[40];
extern int packet_counter ;
extern HL temp_data[10];

//! Wireless connection variables
extern char spi_rx_buf[_Buffer_Size] ;
extern char spi_tx_buf[_Buffer_Size];
extern char Address[_Address_Width];
```

### Management and Monitoring
These variables are used for managing and monitoring a robot hardware.

```c
//! System variables
extern int summer;
struct free_wheel_cause
{
	bool wireless_timeout ;
	bool motor_fault ;
	bool low_battery;
};

extern uint8_t number_of_sent_packet  , number_of_received_packet ;
extern enum Data_Flow data;
extern struct Robot_Data Robot;
extern struct free_wheel_cause free_wheel;

//! ADC variables
extern float adc_m0, adc_m1, adc_m2, adc_m3, adc_bat, adc_temperature, adc_bandgap;
extern float adc_m0_offset, adc_m1_offset, adc_m2_offset, adc_m3_offset;
extern float adc_gain, adc_offset;
extern bool current_offset_check ;
//! Time
extern uint64_t seconds;
```
#### Management and Monitoring of kick board

```c
//! boost & buck variables
enum last_kick_order {no_order ,sensor_kick ,kick , button_kick};
struct boost_buck_status
{
  bool failure;
  bool charge_flag;
  bool kick_flag;
  bool chip_flag;
  bool dont_charge;
  enum last_kick_order lko;
  uint16_t charge_counter;
};
extern struct boost_buck_status bbs;
```
You may need these in debugging :)

```c

//! Test variables
extern int test ;
extern HL tt[5];
#endif /* FUNCTIONS_H_ */

```