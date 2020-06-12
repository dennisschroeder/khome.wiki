Khome was written with security in mind. That means we wrote Khome with a fail first approach.
We detected three different application stages the application runs through. Every stage with a slightly higher level of negativity in consequences, if you, the user, is not aware of any failure that might occur. The three stages are: 

## Stage I: Compile time
At first, we always try to fail at compile time. Remember: "The compiler is our friend!".
But not everything can be checked at compile time. Therefore we need to wait till Khome gathers some more informationen.

## Stage II: Khome starting
### Entity Registration Validation
As soon as Khome is connected with your home assistant instance and successfully authenticated themself, it requests all entity states that are configured in your home assistant instance, with their initial state.
But before we enrich all Khome entities, it checks if the entity you created in Khome, also exists as home assistant entity in your your home assistant instance. To achieve this, we simply check if the registered entity matches any entity in the above mentioned entity state request. If not, the Khome start sequence get's aborted and your Khome application exits.

### State and Attribute casting
Only when the entity registration validation sequence is successful, Khome enriches all entities with their initial state. At this time, Khome also tries to cast the information about the entities from the above mentioned entity state request to the state and attributes that were set as type parameter in your Sensor or Actuator at design time. If the mapper can't resolve, map and cast the property types, the Khome initial state setting sequence get's aborted and your Khome application exits.

## Stage III: Khome observing
The most dangerous failure that can occur, happens in an observer function, since those will be detected only (far) in the future. Think about an observer function that should gets executed when a smoke detector sensor signals a detection. But it fails. Not good! So we encourage you to be careful in what you do in your observers. All we can do here to protect you is to serve two error handlers:

### Error response handler
--- Not implemented in the current version yet ---

### Observer exception handler
--- Not implemented in the current version yet ---

There are default versions of the above that creates a persistant notification about any error that happens in an observer so Khome is not a black box anymore. If you like to write your own error handler e.g. to notify your phone, send an email, let googlehome/alexa say something or even flash some lights in your house in red, this is all up to your taste and possibilities.