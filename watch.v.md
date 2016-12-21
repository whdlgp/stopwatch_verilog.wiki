# watch.v
It is a module that constructs the stopwatch by using other modules produced for each module.

# Input and Output

## Input
```
	input mclk, //master clock, 1Mhz
	
	input b0, //push button 0 input
	input b1, //push button 1 input
	input b2, //push button 2 input
	input reset, //reset switch input
```
## Output
```
	output [6:0] segMin1, //10 digits of time in minutes
	output [6:0] segMin2, //1 digits of time in minutes
	
	output [6:0] segSec1, //10 digits of time in seconds
	output [6:0] segSec2, /1 digits of time in seconds
	
	output [6:0] segmil1, //digits representing 0.1 seconds
	output [6:0] segmil2, //digits representing 0.01 seconds
	
	output [3:0] led //LED bar turns on every 0.2 seconds
```

## Modules
### buttonStateMachine
```verilog
buttonStateMachine bsm(	.mclk(mclk), .b0(b0), .b1(b1), .b2(b2), .reset(resetin)
						, .run(runState), .b1pos(b1Posedge), .b2pos(b2Posedge), .resetAll(resetAll));
```

Toggle RUN and STOP status by taking button 0 as input.  
Originally I wanted to use buttons 1 and 2 to toggle some state, but I thought it would be better to use it in other modules, so I connected the input to the output as is.  

### timer
```verilog
timer gettimer(	.mclk(mclk), .reset(resetAll)
				, .run(runState), .b1Posedge(b1Posedge)
				, .minute(min), .second(sec), .ms10(mil)); //분, 초, 0.01초 받음
```  
It takes 1Mhz clock and outputs it in minutes, seconds, and 0.01 second units.  

### ledbar
```verilog
ledbar ledb(.mclk(mclk), .b1(b1Posedge), .reset(resetAll), .run(runState), .led(led));
```  
If the stopwatch is in the RUN state, it will blink one LED every 0.2 seconds, and all four LEDs turn off again.  

### seg7Display 
```verilog
seg7Display seg(.mclk(mclk), .reset(resetAll)
				, .run(runState), .b2Posedge(b2Posedge) //상태정보
				, .min(min), .sec(sec), .mil(mil) //시간 정보
				, .minHigh(segMin1), .minLow(segMin2) //출력할 디스플레이
				, .secHigh(segSec1), .secLow(segSec2)
				, .milHigh(segmil1), .milLow(segmil2));
```  
It takes time in minutes, seconds, 0.01 second, and displays it as 7 segment display.

