Welcome to the wikipedia for the Screeps AI, TheSwarm.  If anyone other than myself somehow ends up reading this, feel free to reach out to me to ask questions or submit pull requests.  At the writing of this page, TheSwarm is in early development.  Launch v1.0 is expected to complete by March 20th, 2018.  v1.0 of TheSwarm will have only the most basics, but will be enough to have as a starting place for someone else to be able to quickly get in to just programming their AI.

* Memory - Memory isn't as tightly controlled as I'd prefer.  But as of v1.0, defining new memory types and expanding existing ones is very simple to do by extending existing types and adding to the types files.
* Types - Types in TheSwarm are based on an enum `SwarmType`.  This enum defines a pairing of memory type and a corresponding type represented by the enum value.  E.g. [`declare interface ISwarmCreep extends ISwarmRoomObjectBase<SwarmType.SwarmCreep, SwarmDataType.Creep, Creep> { }`](https://github.com/Deign35/TheSwarm/blob/e306be61347f3fbdaa14230fbb700cf5edcd04e5/SwarmOS/decl/SwarmTypes.d.ts#L25).

After launching v1.0, work on v1.1 will begin for the next major aspect of TheSwarm AI.  *Modules* are classes that are loaded by a SwarmObject (A Memory/Type pairing).  These classes can be tightly coupled with a specific SwarmType or generalized to be able to work on multiple types.

* Tightly Coupled - A module for determining how to create different compounds with the labs.
* Loosely Coupled - A module for structures to acquire energy for spawning, towers, upgrading, etc...