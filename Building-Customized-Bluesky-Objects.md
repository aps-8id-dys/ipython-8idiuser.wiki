
Here's a list of Bluesky class in the current Bluesky framework:

`EpicsSignal` (Epics PV)

`EpicsSignalRO` (Epics PV, readout only)

`EpicsSignalWithRBV` (Epics PV with Readback)

`EpicsMotor`

`Component` (can inherit from EpicsSignal or EpicsMotor)

`FormattedComponent`

`Device`

How do we:

1. Know when to use which class?
2. Check the variable requirements for each class?
3. Define new class from attributes in old class?

