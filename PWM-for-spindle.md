**PWM realted settings in the config.h**

`  
#define use_pwm 1 // use of pwm output  
#define pwm_count 1  
#define pwm_pin {PIN_19} // PWM GPIO for the module (GPIO 13, GPIO 14)  
#define pwm_invert {0} // Invert the PWM signal (1 = inverted, 0 = not inverted)  
#define default_pwm_frequency 10000 // default pwm frequency in Hz if not specified in the HAL configuration  
#define default_pwm_maxscale 4096 // default pwm max scale if not specified in the HAL configuration  
#define default_pwm_min_limit 0 // default pwm min limit if not specified in the HAL configuration  

`  

 --`use_pwm` 0 or 1 if you want to build the pico firmware with pwm support  
 --`pwm_count` 1 - 16 number of PWM outputs, with limitations, see the rp2040 or the rp2350 related doc.  
 --`pwm_pin {11, 12}` GPIO numbers or use 'pwm_pin {PIN_13, PIN_14}' if you are more familiar with pin numbers  
 --`pwm_pin {0, 1}` inverts the corresponding pwm pin.  
 --`default_pwm_frequency` default for the hal driver, the maximum resolution is in 1980Hz (16bit)  
 --`default_pwm_maxscale` by default set to your maximum spindle speed  
 --`default_pwm_min_limit` if you are try to set below this the pwm is stays on the minimum   

