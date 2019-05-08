##  SUB SYSTEM NAME
### DISPENSING UNIT

##  FABRICATION PLAN
High density foam was used to make a container which dispenses chocolates.
##  INTERACTION AND ASPECT DETAILS
This subsystem dispenses chocolates if the game is won .Whenever game is won there is spatial interaction which rotates the servo and the chocolate is dispensed.
## PROGRAM
`if(data=='6')//high`
         {
          
          digitalWrite(5,HIGH);``
         for (pos = 0; pos <= 180; pos += 1) 
         { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  `for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees`
    `myservo.write(pos);              // tell servo to go to position in variable 'pos'`
    `delay(15);                       // waits 15ms for the servo to reach the position`
  `}`
         `}`
         `else if(data=='4')`
         {
          
         digitalWrite(6,HIGH);
          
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

done=0;


  }


          digitalWrite(7,LOW);
          
          digitalWrite(6,LOW);
          
          digitalWrite(5,LOW);
  
}
## IMAGE
![p3](https://user-images.githubusercontent.com/47136960/57348453-bb5b2080-7173-11e9-94a7-c8801f3eed6b.jpg)