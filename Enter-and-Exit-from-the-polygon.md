# Goal
Announce (Toast maybe) when the user enter/exit the fence polygon

# Tasks
* Listen to GPS location changes
* On Location Change - check if there was a state change (the user enter/exit the polygon)

## Listen to GPS changes
* Declare a `Location Manager` - which has access to the location of the device
* Declare a `Location Listener` - declares what to perform when a location change occurs