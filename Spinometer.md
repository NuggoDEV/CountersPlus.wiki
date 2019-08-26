The Spinometer was introduced in Counters+ 1.4.1. It displays the rotational speed of your controllers, in Degrees Per Second, and changes color depending on how close you are to SteamVR's old limit of 3600 Degrees Per Second.

## Speed VS Spinometer
A common confusion is between the Speed and Spinometer counters, more specifically, what metrics do they measure?

**Speed** Counter measures the *positional velocity of the tips of your Sabers in meters per second.* The metrics are measured in one frame, so with a top speed of 57, *in one frame the tips of your sabers were traveling at 57 meters per second.*

**Spinometer** measures the *rotational velocity of your controllers in degrees per second.* The metrics are measured in one second, so with a high value of 2870, *in one second your controllers spun 2870 degrees.*

## Configuration Options
*See [Counter](https://github.com/Caeden117/CountersPlus/wiki/Counter) for the basic configuration options.*

#### Mode
Mode is an generic option, found throughout many counters, that changes its display and functional behavior.

Please be aware that some counter settings will not reflect in some Mode options.

The Mode options for Speed Counter are:

|Mode|Description|
|-|-|
|**Original**|Default mode, showing your controller's velocity every second.|
|**Split**|**Original**, but the metric is split between both controllers.|
|**Highest**|Displays the highest speed your controllers have reached in a song.|