> [!IMPORTANT]
> ## OpenGTANG & GTANG merge in progress!
> OpenGTANG is being merged back into [GTANG](https://github.com/Treto420/GTANG). Treto420 and SystemDetonation are combining both into one mod, **v3.00**, and will keep working on it together in Treto420's repo. Motorcycles come along with it.
>
> - The merged build is on GTANG's [`3.0` branch](https://github.com/Treto420/GTANG/tree/3.0). It's still being tested.
> - Once it's tested, 3.0 becomes GTANG's `main`, and new updates will come from there.
> - Until then, everything below is unchanged and v2.86.4 still works.

# OpenGTANG: motorcycle support

**Ride BeamNG.drive's motorcycles in GTA V's world.**

This branch is about OpenGTANG's motorcycles: how they work, how to ride one, and the bike settings. Everything else (installing, cars, trucks, the F7 menu, the full settings list) is in the **[main README](https://github.com/SystemDetonation/OpenGTANG#readme)**. Get the mod from **[Releases](https://github.com/SystemDetonation/OpenGTANG/releases/latest)**.

OpenGTANG is a fork of [GTA x Beam](https://github.com/Treto420/GTANG) by **Treto420** (MIT licence). Motorcycles were added in OpenGTANG 2.84 and are in every release since.

> Single-player only (story mode). Free, non-commercial fan project; not affiliated with Rockstar Games or BeamNG GmbH.

## Contents
- [How it works](#how-it-works)
- [Riding a BeamNG bike in GTA](#riding-a-beamng-bike-in-gta)
- [Leaning](#leaning)
- [Getting off and back on](#getting-off-and-back-on)
- [Crashing and being thrown off](#crashing-and-being-thrown-off)
- [GTA's bikes in traffic](#gtas-bikes-in-traffic)
- [Bike settings](#bike-settings)
- [Starting a ride (F10)](#starting-a-ride-f10)
- [Known issues](#known-issues)
- [History](#history)

## How it works
The mod works like it does for cars: BeamNG.drive runs your bike's physics, and GTA V runs the world around it.

- **BeamNG's bike is the real one.** Its engine, suspension, lean, grip and damage are all BeamNG's. What you see in GTA is BeamNG's bike, drawn at BeamNG's position and lean.
- **GTA has a hidden bike under it.** GTA needs a vehicle of its own to put you on, to give the world something to collide with, and to pose your rider. The mod picks a GTA motorcycle of the same kind and keeps it moving with BeamNG's bike.
- **On a bike, the hidden bike keeps GTA's ground.** Cars ignore GTA's map in drive mode (`PuppetNoMap`), but a bike doesn't. Without ground under it, GTA thinks the bike is in the air all the time and your rider plays the bail-out flail.
- **Crashes are weighed bike to bike.** When GTA's hidden bike hits something, the push reaches BeamNG's bike in full, not scaled down as if BeamNG's bike were a 1.5 t car.

## Riding a BeamNG bike in GTA
1. Install OpenGTANG for both games (see the [main README](https://github.com/SystemDetonation/OpenGTANG#install)).
2. In BeamNG, load **Grid, Small, Pure** and spawn a motorcycle.
3. In GTA (story mode), press **F7** and pick **Get car from BeamNG**. It exports BeamNG's bike and gets you on the GTA motorcycle that matches it. The classic keys work too: **Shift+F11** gets it, **F11** puts it on the GTA bike you're on.
4. Press **F10** to ride with your own BeamNG controls. **F10** again stops.

**Matching:** GTA puts every motorcycle in one class, so OpenGTANG sorts GTA's bikes into kinds itself: choppers (Daemon, Hexer, Avarus...), cruisers (Bagger, Sovereign...), sport bikes (Bati, Akuma, Hakuchou...), dirt bikes (Sanchez, BF400, Manchez...) and scooters (Faggio). BeamNG's Body Style picks the kind, then the seat height and size pick the bike. A bike always gets a bike, and every pick is remembered for that BeamNG vehicle.

## Leaning
GTA leans its own bikes from the front wheel's steer, and poses the rider from that lean. If the mod forced a lean onto GTA's bike from outside, GTA would balance against it and the rider would hang off the wrong way. So GTA leans the bike itself, and the mod steers it to match:

- Each tick, GTA's steer follows BeamNG's lean: upright is straight, leaning right is steering right.
- The gap between GTA's lean and BeamNG's adds extra steer, so GTA's bike catches up.
- The bike you see is always drawn at BeamNG's exact lean. The steer only makes GTA's hidden bike and your rider follow it.

## Getting off and back on
- **Getting off (or being thrown off):** BeamNG keeps the bike going: it slides, rolls on or tips over as BeamNG's physics say, with no brakes put on it. GTA's bike follows BeamNG's (its lean and roll exactly, its position loosely), so it doesn't stop dead. *(since 2.86.2)*
- **Once BeamNG's bike comes to rest** (still for 0.6 s), or you walk up to lift it, GTA's bike is left to GTA lying exactly as BeamNG's lies, so GTA lets you lift it like any fallen bike. BeamNG's bike then parks.
- **Getting back on:** BeamNG's bike is put upright and repaired where GTA's bike stands, and BeamNG takes over again. You don't need to press F10 again.
- A bike that leans onto its stand when it's put down still counts as facing the right way.

## Crashing and being thrown off
You're still thrown off in a crash, GTA style, but **BeamNG's bike decides when** (since 2.86.1):
- When BeamNG's bike **falls over**: leaning past 70° for 0.15 s.
- When BeamNG's bike **crashes hard**: losing 30 km/h within 0.1 s.

After you come off, the bike carries on as BeamNG's physics say (see [Getting off and back on](#getting-off-and-back-on)).

GTA can't throw you off by itself while you're riding a BeamNG bike. In 2.86 it could: a small prop could tip GTA's hidden bike while your BeamNG bike rode on upright, and you came off for nothing. GTA's own knock-off comes back as soon as drive mode ends.

## GTA's bikes in traffic
When you ride or drive into GTA's motorcycles and bicycles, BeamNG handles the crash too:
- One of the crash boxes waiting in BeamNG is bike-size (0.8 × 2.2 m, 250 kg). A GTA bike about to meet you gets it, so you really hit something.
- A GTA bike only ever gets the bike box, never a car or truck box.
- Hit it hard enough and its rider is knocked off.

## Bike settings
In `GtaBeamD1.ini` (Ctrl+F11 reloads it in game; the F7 menu has the lean settings under **Bikes**):

| Setting | Default | What it does |
|---|---|---|
| `BikeLeanSteer` | `1.0` | GTA's front-wheel steer at full lean (0 to 1). `0` turns lean steering off; `-1` if your rider leans the wrong way. |
| `BikeLeanFullDeg` | `40` | The lean (degrees) that gives `BikeLeanSteer` in full. |
| `BikeLeanFeedback` | `1.5` | Extra steer from the gap between GTA's lean and BeamNG's. |
| `BikeThrowBy` | `1` | `1`: BeamNG's bike decides when you're thrown off. `0`: GTA decides (as in 2.86). |
| `BikeKnocksProps` | `1` | `1`: small props are knocked over instead of stopping the bike (2.86.4). `0`: GTA's props stop it, as before. |
| `BikeThrowLeanDeg` | `70` | BeamNG's bike leaned past this for 0.15 s: you're thrown off. |
| `BikeThrowKmh` | `30` | BeamNG's bike lost this much speed within 0.1 s: you're thrown off. `0`: never by speed. |
| `TrafficProxies` | `5` | Crash boxes for GTA traffic; the 5th is the bike box. |

## Known issues
- **GTA can still move its hidden bike on its own.** A prop BeamNG has no box for (a hydrant, a small sign) can push or tip GTA's hidden bike. The mod snaps it back to BeamNG's bike, and since 2.86.1 that no longer throws you off. Planned for 2.87: the hidden bike only moves with BeamNG's.
- In first person you sit in GTA's bike's seat, not BeamNG's. Matching picks the closest seat, and seat adjust (Ctrl+Shift+F10) fine-tunes it.
- GTA has no exact match for some BeamNG bikes. The closest of the same kind is used.

## Starting a ride (F10)
Since 2.86.2, F10 puts BeamNG's bike on the streamed GTA ground and checks that it stands before it is streamed into GTA. If it falls through (the ground's collision wasn't ready yet), it's put back and checked again. GTA's bike is held still meanwhile, about half a second.

## History
- **2.84:** motorcycles: BeamNG bikes on GTA bikes, lean steering, getting off and on, bike crash weights.
- **2.85:** bike matching by kind, the bike crash box for GTA's bikes, bikes landing on their stand.
- **2.86.1:** BeamNG's bike decides when you're thrown off.
- **2.86.2:** a bike you come off keeps going with BeamNG's physics until it rests; F10 streams the bike only once it stands on the ground.
- **2.86.3:** the drawn bike keeps turning between BeamNG's updates, so falls and spins look smoother. GTA's hidden bike is handled as in 2.86.2 (the car turn lock is for cars only).
- **2.86.4:** small props (bins, cones, signs) are knocked over when your bike hits them, with only a small bump; sturdy ones (bollards, hydrants, lamp posts, fences) still stop it. F7 > Bikes > "Knock small props over" (`BikeKnocksProps=1`).

Credits: GTA x Beam by [Treto420](https://github.com/Treto420/GTANG). The full credits and licences are in the [main README](https://github.com/SystemDetonation/OpenGTANG#credits-and-licences).
