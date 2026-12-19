# Crosstown 42

A 3D city bus driving game that runs in the browser, built with [three.js](https://threejs.org/). No install and no build step: it is a single `index.html`.

Choose a route and use the arrows beside the bus name to pick a vehicle. Open **Route map & controls** for the stop list or **Settings** for time, traffic and graphics. Each run keeps its own saved progress and best score. Continuing a shift restores its bus.

- **Mountain pass** starts on the snowy approach to Pine Hollow. Serve Glacier View and Summit Pass before descending to Snowcap Village.
- **Coast Road** runs from Seal Rock to Palm Bay via Lighthouse Point and Sandy Cove. There are two lanes in each direction. Cars signal, check for space and pass slower traffic. Try **Settings → Traffic → Rush hour** for the busiest drive.
- **Ring Road** serves four stops on Line 17 around the city perimeter.
- **Old Town** connects Bell Street to Harper Square on Line 8.
- **Full Crosstown** starts at the city depot. Serve seven downtown stops, leave through the north gate tunnel and follow the cliff road above the beach to the mountain pass.

The coast has two optional forks and the mountain pass has three. Follow the green signs to take an alternate road. All five rejoin the main road before the next stop. On the minimap, white shows the alternate path and amber shows your current route.

## Fleet

| Bus | Capacity | Empty weight | Peak torque |
| --- | ---: | ---: | ---: |
| Apex Tourer | 36 | 13,100 kg | 1,390 Nm |
| Metro S12 | 52 | 11,750 kg | 1,080 Nm |
| Heritage 72 | 40 | 12,500 kg | 1,150 Nm |

All three use a 12-metre chassis. The Apex has the most torque for climbing, the Metro carries the largest load, and the Heritage uses the original bus's diesel tuning.

## Features

- Driver's-seat view with a full bus interior, working side mirrors, a live instrument cluster and a driver who reaches hand over hand on tight turns
- Six-speed automatic gearbox with a diesel torque curve, air brakes, axle load transfer and passenger weight
- Tyre grip and sliding, black ice, hills, suspension and collisions
- Live traffic: city cars that obey traffic lights, rival bus lines, highway traffic that overtakes slow vehicles
- Passengers board and alight at every stop, with fares, a timetable, comfort and damage scoring
- Morning, sunset and night, three traffic levels, progress saved at every stop
- Phone controls in both portrait and landscape

## Controls

| Action | Keys |
| --- | --- |
| Start engine | `I` |
| Drive, brake, reverse | `W` `S` or arrow keys (hold brake when stopped to reverse) |
| Steer | `A` `D` or arrow keys |
| Doors | `F` |
| Indicators | `Q` `E` |
| Horn | `H` |
| Parking brake | `Space` |
| Cycle retarder from off through levels 1–3 | `R` |
| Camera | `C`, drag to look around, scroll to zoom |
| Look left, right, back | `Z` `X` `V` |
| Route map | `N` |
| Headlights | `L` |
| Pause | `P` or `Esc` |
| Sound | `M` |

A gamepad also works: left stick steers, triggers drive and brake, A opens the doors.

## Phone controls

The steering wheel rotates 360° in either direction. The front wheels turn up to 46° at parking speeds, with less lock at higher speeds. A 75° thumb sweep around the rim reaches full lock. You can also start on the angle display in the center and slide left or right. Small movements near the center give you finer control, and the wheel returns to center when released.

Tap **START** to crank the engine. Hold **GAS** with your right thumb and drag around the rim of the steering wheel with your left thumb. Release the wheel to straighten up. Hold **BRAKE** to slow down and release it when stopped. Keep holding it after stopping to reverse. The start button becomes **DOORS** once the engine is running.

## Driving from the cab

Press **I** and wait for the engine to start. The transmission shifts automatically from D1 through D6. The orange bar above the speedometer shows brake pressure. The green bar above the tachometer shows throttle. Start braking early with a full bus and release **S** once stopped to avoid engaging reverse.

The driver's view turns slightly into bends. Scroll to change the field of view or hold **Z** or **X** to check the sides.

On downhill stretches, press **R** to select a retarder level and release the accelerator. Higher levels slow the bus more. Use the brake pedal to stop. The highway display shows elevation, road grade and retarder level.

## Run it locally

Open `index.html` in a browser. An internet connection is needed the first time to load three.js and the fonts from their CDNs.
