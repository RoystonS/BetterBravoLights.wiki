Better Bravo Lights (referred to as 'BBL' for short) aims to be a 'better' replacement for the Aerosoft Honeycomb Bravo Throttle lights tool (which is sometimes referred to as the "AFC bridge").

Note that Better Bravo Lights is completely standalone and does **not** require the original Honeycomb Bravo lights driver.

BBL provides a number of significant improvements over the original Aerosoft/Honeycomb Bravo Lights driver:

## Multi-aircraft support

BBL supports different configurations for different aircraft; this is critical because oil pressures, fuel pressures and battery voltages vary wildly from aircraft to aircraft. A configuration that says "Light the 'LOW OIL PRESSURE' light if the oil pressure is less than 30 psi" is useless on an aircraft whose oil presure never rises above 20 psi. So it's critical to have aircraft-specific configurations. BBL supports this. In contrast the AFC Bridge supports only _one_ configuration across all aircraft.

## Instantaneous light response

The standard Honeycomb AFC bridge only updates lights on the Bravo throttle once per second.

In contrast, BBL updates all lights instantaneously when the conditions that the lights are linked to change.

This is vital when using autopilot buttons: with immediate updates, if an autopilot button doesn't light up when you press it, it should be because the autopilot is rejecting that mode request, not because the lights tool is waiting a second or two before lighting up the button. If you use an aircraft such as the Hawk T1 which has flashing warning lights, the Bravo lights will flash along with them. The AFC Bridge only updates lights every second, so such flashing lights will behave very strangely.

## Lots of out-of-the-box configurations

BBL comes with a complete set of configurations for all of the aircraft that come bundled with all variants of MSFS.

## Support for addons

BBL supports both A: variables and L: variables. Putting the technojargon to one side, if you want to make the MASTER WARNING and MASTER CAUTION lights work, you need a tool that can read L: variables from MSFS. AFC Bridge cannot support L: variables.

## Easy configuration

If you need to change the BBL configuration - for instance, to add entries for a new aircraft - BBL offers significant advantages over AFC Bridge:

- Changes to the configuration file are applied within a second; AFC Bridge requires a flight restart, which is problematic if you're modifying the configuration based on a scenario that's non-trivial to establish.
- It provides a dedicated 'debugger' user-interface to help with the development of conditions, showing condition expressions for each light and a real-time view of the relevant simulator variables.
- It supports more sophisticated conditions (specifically, any combinations of variables, constants and arithmetic).
- The configuration file is a fraction of the size of the AFC Bridge configuration file, and much more readable.

# What's the status of it?

- With a fair following wind, it all works fine; I've been using it day-to-day for some time.
- Error-handling is minimal right now so you may not get good feedback if you get the configuration wrong.

It won't break anything - so it's safe to try it out - but it may not complete or bulletproof just yet.

Want to give it a try? Head over to the [Installation](./Installation) page and you'll be up and running in a few minutes.