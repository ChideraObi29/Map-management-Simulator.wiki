# This section shows how I am planning to use these concepts & techniques in my system.

## Polymorphic Behaviour (using override)

Admin and Manager both share the function SearchUser().

However, the Admin can search for all users and the Manager can only search for clients.

## Overloading 

The client can search maps by
* Name
* Game title
* ID

## Friendship 
Showing IDs of clients to only admin and manager using the function friend.

## Static Members 
Counting registered users in the system and displaying them to the admin menu section.

## Constructors 
I will constructor in classes including maps and users.

## Pointers
Storing pointers to Map objects rather than storing the actual Map objects directly.

## Functional Pointers 
The function to purchase a map by a client will use a function pointer.

## Memory Management within classes
Destroying objects pointers when the program is shut down. 

## Exception Handling using Exception Classes (Inheriting from Exception)
For when client cannot afford a map, unavailable maps, completing purchase.

## Operator Overloading 
The manager can check if 2 maps have the same name.