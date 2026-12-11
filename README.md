# Exp-6-Waveform-Generation-using-TMS320C6745-Processor

#          Waveform-Generation-using-TMS320C6745-Processor
# AIM: 
          
  To generate following waveforms using-TMS320C6745-Processor
  a.Triangular Waveform
  b. Sawtooth waveform
  c. Square Waveform

# Software REQUIRED: 

  PC Installed with CC V4
CCS v4
TMS320C6745 KIT
USB Cable
5V Adapter

# Procedure for build a project on wave generation using TMS320C6745 DSP



# Program for Triangualar wave generation using TMS320C6745 DSP

#include <stdio.h>

#define MAX_VAL 1000
#define MIN_VAL 0
#define STEP 50

unsigned short dac_out;

void delay(unsigned int count) {
    unsigned int i;
    for(i = 0; i < count; i++);
}

void main() {
    dac_out = MIN_VAL;
    
    while(1) {
        // Ramp UP
        while(dac_out < MAX_VAL) {
            dac_out += STEP;
            // Write dac_out to DAC registers or buffer
            delay(100); 
        }
        // Ramp DOWN
        while(dac_out > MIN_VAL) {
            dac_out -= STEP;
            // Write dac_out to DAC registers or buffer
            delay(100);
        }
    }
}



# Program for Sawtooth wave generation using TMS320C6745 DSP

#include <stdio.h>

#define MAX_VAL 1000
#define MIN_VAL 0
#define STEP 50

unsigned short dac_out;

void delay(unsigned int count) {
    unsigned int i;
    for(i = 0; i < count; i++);
}

void main() {
    dac_out = MIN_VAL;
    
    while(1) {
        // Linear Ramp UP
        for(dac_out = MIN_VAL; dac_out < MAX_VAL; dac_out += STEP) {
            // Write dac_out to DAC registers or buffer
            delay(100);
        }
        // Sudden drop to minimum
        dac_out = MIN_VAL;
    }
}




# Program for Square wave generation using TMS320C6745 DSP

#include <stdio.h>

#define HIGH_VAL 1000
#define LOW_VAL 0

unsigned short dac_out;

void delay(unsigned int count) {
    unsigned int i;
    for(i = 0; i < count; i++);
}

void main() {
    while(1) {
        // High level
        dac_out = HIGH_VAL;
        delay(1000);
        
        // Low level
        dac_out = LOW_VAL;
        delay(1000);
    }
}



# OUTPUT

![Uploading image.png…]()

# RESULT
