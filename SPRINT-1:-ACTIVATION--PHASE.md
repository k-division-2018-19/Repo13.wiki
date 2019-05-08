##  SUB SYSTEM NAME
### ACTIVATION UNIT

##  FABRICATION PLAN
High density foam was used to make a container which took input as coins.
##  INTERACTION AND ASPECT DETAILS
This subsystem initiates the activation of game .Whenever IR sensor detects the coin there is data interaction which makes the DC motor to rotate and the game starts.
## PROGRAM
`#include <Servo.h>`
`Servo myservo;`
`int pos=0;`
`char data=0;`
`const int buzzer=8;`



`void setup() {`
  `myservo.attach(9);`
 ` Serial.begin(9600);`
  `pinMode(12,INPUT);`
`  pinMode(10,OUTPUT);`
  `pinMode(11,OUTPUT);`
 ` pinMode(buzzer,OUTPUT);`
  `pinMode(7,OUTPUT);//YELLOW`
  `pinMode(6,OUTPUT);//RED`
  `pinMode(5,OUTPUT);//GREEN`
  
  
  

`}`
`void loop()`
`{`
  `int done=1;`
  `while(done)`
  `{`

`int ir_state=digitalRead(12);`
  `Serial.println(ir_state);`
  `if(ir_state==LOW)`
  {
   
      while(data!='2')//stop
      {
       digitalWrite(10,HIGH);
       digitalWrite(11,LOW);
       data=Serial.read();
       }
       
       digitalWrite(10,LOW);
       digitalWrite(11,LOW);
       
   
    
}
## IMAGE
![p1](https://user-images.githubusercontent.com/47136960/57348447-b5653f80-7173-11e9-8e20-1205df132d7e.jpg)


