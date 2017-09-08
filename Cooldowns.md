```
//Add cooldown for 10 seconds. 
//This will overwrite any other cooldowns with the same identifier. Make sure that it is unique!
Cooldown.addCooldown("some unique identifier", 10000); 
```
```
//When the cooldown is 0 it will be removed from memory. 
//If you try to access a cooldown with an invalid identifier, the method will return 0.
long cooldown = Cooldown.getCooldown("some unique identifier");

if (cooldown == 0){ //The method will never return a value below 0
  System.out.println("Cooldown expired!");
} else {
  System.out.println("You still need to wait " + cooldown / 1000 + " seconds.");
}
```
```
Cooldown.removeCooldown("some unique identifier"); //Set cooldown to 0
```