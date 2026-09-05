# Stargate Mapper 1.1.4

## Fixes
- Fixed a BlueMap shutdown error where Stargate Mapper could leave static BlueMap API callbacks registered after the plugin disabled.
- BlueMap API listeners are now unregistered during Stargate Mapper shutdown.
- BlueMap reload handling no longer queries the Stargate API while BlueMap is disabling.

## Validation
- Built with Java 21 using `mvn -DskipTests package`.
- Tested on Paper 1.21.10 with BlueMap 5.13.
- Confirmed server startup succeeds and BlueMap shutdown completes without the previous StargateMapper classloader stack trace.

## Notes
- Stargate Mechanics and Stargate Interfaces may still need separate updates if they reference removed Stargate API events such as `StargateSignFormatGateEvent`.
- BlueMap map configs should point to existing world folders; missing worlds such as `Babylon` are a server configuration issue, not a Stargate Mapper issue.