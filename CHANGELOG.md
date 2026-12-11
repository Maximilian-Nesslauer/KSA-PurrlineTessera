# Changelog

## 1.1.3

Antennas and a meal limit for KSA build version 2026.12.7.6067, validated against that build and needing it. KSA 2026.12.7.6067 gives an uncrewed vehicle control only while it has a signal, so the Avionics Box and the Crew Cabin now have a built-in antenna with a range power of 1,000 km and a relay power of 5 W, which reaches a ground station up to 500,000 km away. The game also made meals ten times denser, so the Crew Cabin now has a limit of 27 meals and keeps the supply of earlier builds (two kittens for 4.5 days). Part IDs, shapes, colliders and masses are the same as in 1.1.2. This version does not work on older KSA builds, because the game drops the part rows with the new data; use 1.1.2 there.

## 1.1.2

- Mark the mod as compatible with KSA 2026.11.25.5949. No functional changes.

## 1.1.1

- Widen the Floodlight beam and reduce glare at the lens and on nearby surfaces.

## 1.1.0

- Add a two-seat crew cabin with an interior, EVA exits, crewed control, about four days of supplies and a 905 kg polyethylene storm shelter liner.
- Add the 14 kg Avionics Box with a 720 kJ battery and a 20 W draw, and the 2.5 kg, 40 W Floodlight with 90 degrees of tilt. The light starts off.
- Set the Mizar gimbal slew limit to 8 degrees per second.
- Add surface mounts to the Sphere Tank and Capsule Tank. Adjust stack placement and deck picker angles. Preserve existing part IDs and connector order.

## 1.0.1

Works with KSA build version 2026.11.16.5901 and needs it. KSA 2026.11.16.5901 moved the minimum throttle of an engine from the combustion chamber to the rocket, so with Tessera 1.0.0 the engines Mizar and Mizar Fixed did not load. The minimum throttle (10 percent) is now in the new place. Part Ids, shapes, colliders, masses and saved vehicles are the same as in 1.0.0. This version does not load on older KSA builds; use 1.0.0 there.

## 1.0.0

First release, validated against KSA build version 2026.11.10.5801: a modular lunar lander kit of 18 parts with 38 variants. Hex Deck and Oct Deck; Wall, Half and Taper panels in isogrid, skin, radiator, gold foil and silver foil looks; Solar Wall and Solar Half panels; Thrust Cone, Core Column and Deck Strut; Sphere, Capsule and Drum tanks in bare, gold blanket and silver blanket looks, which hold the true volume of their shape; the engines Mizar and Mizar Fixed; a short and a long landing leg that deploy; and a Lattice Ramp that folds and deploys.
