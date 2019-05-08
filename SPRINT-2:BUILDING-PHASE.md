## ##  SUB SYSTEM NAME
### GAMEPLAY UNIT

##  FABRICATION PLAN
Acrylic sheet,  alluminium  rod and photo paper was used to make the split flap display and it was rotated using DC motor the whole system was covered with acrylic sheet and high density foam . 
##  INTERACTION AND ASPECT DETAILS
This subsystem initiates the game  and asks input using bluetooth .If the right answer is given the blue led glows and there is spatial interaction  to the servo motor which dispenses chocolate else the buzzer goes on and red led goes on  .
## PROGRAM
`data=Serial.read();`
`if(data=='3')//even`
`{`
`while(data=='3')`
        `{ `
          `digitalWrite(7,HIGH);`
          `tone(buzzer, 1000); // Send 1KHz sound signal...`
         `delay(1000);        // ...for 1 sec`
         `noTone(buzzer);     // Stop sound...`
        ` delay(1000);        // ...for 1sec`
         
         data=Serial.read();
         }
         digitalWrite(7,LOW);
         
         if(data=='4')//low
         {
          digitalWrite(5,HIGH);
          
         for (pos = 0; pos <= 180; pos += 1) 
         { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  `for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees`
   ` myservo.write(pos);              // tell servo to go to position in variable 'pos'`
   ` delay(15);                       // waits 15ms for the servo to reach the position`
 ` }`
        ` }`
         `else if(data=='6')`
         `{`
         `digitalWrite(6,HIGH);`
          
         tone(buzzer, 1000); // Send 1KHz sound signal...
         delay(1000);        // ...for 1 sec
         noTone(buzzer);     // Stop sound...
         delay(1000);        // ...for 1sec
         
         tone(buzzer, 1000); // Send 1KHz sound signal...
         delay(1000);        // ...for 1 sec
         noTone(buzzer);     // Stop sound...
         delay(1000);        // ...for 1sec
         
         tone(buzzer, 1000); // Send 1KHz sound signal...
         delay(1000);        // ...for 1 sec
         noTone(buzzer);     // Stop sound...
         delay(1000);        // ...for 1sec
         }
         
         
         

 
}

else if(data=='5')//odd
{
  
`while(data=='5')`
        `{ `
           `digitalWrite(7,HIGH);`
         `tone(buzzer, 1000); // Send 1KHz sound signal...`
         `delay(1000);        // ...for 1 sec`
         `noTone(buzzer);     // Stop sound...`
         `delay(1000);        // ...for 1sec`
         `data=Serial.read();`
         `}`

          digitalWrite(7,LOW);`
## IMAGE
![p2](https://user-images.githubusercontent.com/47136960/57348451-b9915d00-7173-11e9-94c3-1d376316e397.jpg)
