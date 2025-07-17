> Text taken from [_Zee's forum page](https://forum.kerbalspaceprogram.com/topic/181013-ksp-18-112-probes-before-crew-pbc-version-293/)

While designing this mod, I kept these 3 rules in mind:

1) Gameplay first
2) Realism second
3) Vanilla Balance guides Mod Balance

## Contract Pack

*The PBC tech-tree* has been designed to more-or-less force you to launch probes to any given celestial body before you can send crew, at least up to the mid-game if not beyond.

*The PBC contract-tree*, however, tracks Probe Firsts and Crewed Firsts separately and independently. In this contract pack there exist "Layer Locks", such as (Mun & Minmus) before (Duna & Eve) before (etc.), but Probes and Crew progress are separate. This means you aren't pigeon-holed into writing a single "history". If your agency happens to be doing well and is capable of sending Crewed missions to Duna before Probes, then that's fantastic! and you should receive the due acknowledgement *now* without being forced to take necessarily arbitrary steps first. If, on the other hand, your agency is starved of Science due to some early career mishap or some such thing, then you'll be *naturally* forced to send Probes before Crew. (This is all assuming you're using a Life Support mod, which you are, right?)

The point is your natural pace of progression dictates the order in which you receive rewards, not the other way around. Long Live Gameplay!

I'll also point out that the number of steps between "First Visit" and "Planet Complete" has been simplified as compared to vanilla. This is a case where excess granularity was actually a bad thing, it just makes things tedious. Do we really need to separate every possible stage of descent to understand all the steps necessary to complete a landing? I say no. This way is more concise and meaningful.

## Probes

| Name | EC Value |
| - | - |
| 01\. Stayputnik | EC 10 |
| 02\. OCTO  | EC 50 |
| 03\. HECS  | EC 100 |
| 04\. QBE  | EC 250 |
| 05\. Rover  | EC 500 |
| 05\. OCTO2   | EC 500 |
| 06\. MK2 Drone Core | EC 800 |
| 07\. RC -001S | EC 1000 |
| 08\. HECS2 | EC 2000 |
| 09\. RC -L01 | EC 4000 |

Previous EC values were under 50 for nearly all cores.\
Internal Electric Charge increased significantly for all cores, in a progressive tiered manner.\
Represents your agencies increasing proficiency at condensing and utilizing energy storage.\
All Probes now carry an embedded telemetry experiment (details below).

## Crewed CMs

| Name | EC Value |
| - | - |
| 01\. Mk1 Command Pod | EC 100 |
| 02\. Mk1 Lander Can | EC 150 |
| 03\. Mk2 Lander Can | EC 250 |
| 04\. Mk1-3 Command Pod | EC 500 |

Crewed CMS were also given a moderate increase to EC capacity, although not as much as equally tiered cores.

## Crewed Cockpits

| Name | EC Value |
| - | - |
| 01\.    Mk1 Cockpit | EC 50 |
| 01.5 Mk1 Crew Cabin | n/a |
| 02\.   Mk1 Inline Cockpit | EC 100 |
| 03\.   Mk2 Cockpit | EC 200 |
| 04\.   Mk2 Inline Cockpit | EC 250 |
| 04.5 Mk2 Crew Cabin | n/a |
| 05\.    Mk3 Cockpit | EC 1000 |
| 05.5 Mk3 Passenger Module | n/a |

Crewed Cockpits were also given a moderate EC increase.

## Antenna

Antenna
| Name | Type | Vanilla | PBC |
| --- | --- | --- | --- |
| 01\. Communotron 16-S | Direct | 500k | 250k |
| 02\. Communotron 16 | Direct | 500k | 1Mil |
| 03\. HG-5 High Gain | Relay | 5Mil | 20Mil |
| 04\. Communotron DTS-M1 | Direct | 2Bil | 5Bil |
| 05\. RA-2 Relay Antenna | Relay | 2Bil | 2Bil |
| 06\. Communotron HG-55 | Direct | 15Bil | 25Bil |
| 07\. RA-15 Relay Antenna | Relay | 15Bil | 20Bil |
| 08\. Communotron 88-88 | Direct | 100Bil | 100Bil |
| 09\. RA-100 Relay Antenna | Relay | 100Bil | 100Bil |

Antenna ranges and tech unlock positions have been paired in a way to make the research points required in the early game a bit more forgiving, while the late game gets a bit less forgiving.

Direct Antenna now have a longer range than their Relay equivalent. Because antenna unlocks are more spread out from one another, the options are varied and choices will need to be made when designing craft.

If RemoteTech is detected, the above chart is void and all range changes defer to RT. Check the chart map in the Supported Mods section above to see all antenna ranges when using RT.

## Science EXPERIMENTS

Science
| **Experiment** | **Vanilla** | **PBC** | **Occur** | **100% by Return Only** | **Kerbal Needed** |
|-|-|-|-|-|-|
| new. telemetryReport | n/a | **2** | 425 |   |   |
| 03\. temperatureScan | 8 | **4** | 578 |   |   |
| 04\. barometerScan | 12 | **6** | 425 |   |   |
| 08\. gravityScan | 22 | **8** | 544 |   |   |
| 01\. crewReport | 5 | **10** | 560 |   | KN |
| 09\. atmosphereAnalysis | 24 | **12** | 510 |   |   |
| 05\. mysteryGoo | 13 | **12** | 425 | RO |   |
| 07\. seismicScan | 22 | **12** | 170 |   |   |
| 02\. evaReport | 8 | **14** | 425 |   | KN |
| 12\. magnetometer | 45 | **14** | 34 |   |   |
| 10\. mobileMaterialsLab | 32 | **18** | 425 | RO |   |
| 06\. infraredTelescope | 22 | **25** | 17 |   |   |
| 11\. surfaceSample | 40 | **30** | 340 | RO | KN |
| 13\. asteroidSample | 70 | **50** | 10? | RO | KN |

*A couple quick notes when reading this chart:*
The chart is sorted by PBC's least-to-most paying experiments.
The list numbers next to each experiment name represents the order of least-to-most paying experiments *as they are in vanilla, *so you can see how things were moved.
The 'occur' is just my psuedo method of measuring how often each experiment can be done in the universe, and was just used to quickly compare ratios.

There are a total of 13 vanilla science experiments that can be run. Only 4 of them need a Kerbal present to run, *and yet 2 of them have the lowest yields in the game*. The "Kerbal Needed" premium wasn't paying our hard working astronauts enough. With this mods intention of making crewed flights more meaningful, science reward values have been re-balanced to result in a larger percentage of the "total science point pool" belonging to those 4 experiments. (Crew Report, EVA Report, Surface Sample, Asteroid Sample). More importance/reward was given to experiments that are more difficult to integrate into the craft design (Goo, Materials Lab, Infrared).

**With the exception of (Goo, Materials, Surface Sample, and Asteroid Sample), all vanilla experiments can be transmitted for 100% science points.**
This illuminates the second 'premium' experiments should pay, the "100% by Return Only" premium, which these 4 experiments now reflect.
Just an interesting observation, the Surface Sample and Asteroid Sample are the only 2 experiments that get to double dip both premiums, and their payouts reflect this well.
Returning an experiment home always means that experiment never needs to be redone (also true in *most* transmission cases too, see above).
Crew Reports will pay attention to biomes when in low space, but EVA Reports will not (a huge tedium saver).

The net result of all these changes is slower overall science point generation as compared to vanilla. The other net result is a less tedious, more 'achievement-based' satisfying tech crawling experience, imho. I like the general idea of new science experiments being a bit more spread around the tree vs. living exclusively on one branch, it supports more interesting and varied gameplay.
In the case of supported mods that add science experiments, the same methods were applied. Values are tweaked when needed and RO and KN premiums will be reflected. In most cases, if the mods original design requires return for 100% it will remain that way.
## Breaking Ground Deployable Science EXPERIMENTS

Science
| **Experiment** | Vanilla | PBC | Kerbal Needed |
| --- | --- | --- | --- |
| 01\. deployedGooObservation | 45 | 32 | KN |
| 02\. deployedWeatherReport | 60 | 42 | KN |
| 03\. deployedSeismicSensor | 80 | 56 | KN |
| 04\. deployedIONCollector | 100 | 70 | KN |

A simple 30% reduction to all experiment yields from Breaking Ground, keeping in line with the above changes.

## Science MULTIPLIERS

One problem that has long plagued career-mode in KSP is the sudden flood of Science that seems to happen as soon as you arrive at another planet, usually Duna or Eve for most people. In spite of all the science reward nerfs that are mentioned above, it still feels like you suddenly unlock the entire tree all at once with only a single interplanetary orbiter and lander probe. I'm exaggerating of course (*if only a little*) but the vanilla configuration ***is*** scaled completely out of whack and definitely needs tuning. The chart below will really illustrate how quickly the income gets out of hand in vanilla and shows that no matter what you do with your science slider, progress will never scale correctly. It will either be way too slow in the beginning, or way too fast in the mid. Thanks to the ever-valuable efforts of DMagic, we have access to a mod (Science Param Modifier) that allows us to tweak these multipliers.
You will find this mod packaged with PBC starting in Version 2.5 and above.

**Celestial Body Science Multipliers**
| ++ | Vanilla | Vanilla | Vanilla | Vanilla | Vanilla | Vanilla | \|\| | PBC | PBC | ++ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Body | **Landed** | **Splashed** | **FlyLow** | **FlyHigh** | **SpaceLow** | **SpaceHigh** | \|\| | **Landed** | **AllElse** | **Notes** |
| Kerbin | 0.3x | 0.4x | 0.7x | 0.9x | 1x | 1.5x | \|\| | 1.5x | 0.8x | (SpaceAny) and AllElse for Kerbin |
| Mun | 4x |   |   |   | 3x | 2x | \|\| | 3x | 2x |   |
| Minmus | 5x |   |   |   | 4x | 2.5x | \|\| | 3.5x | 2.5x |   |
| Kerbol |   |   | 1x | 1x | 11x | 2x | \|\| | 6x | 2.5x | (SpaceLow) and AllElse for Kerbol |
| Moho | 10x |   |   |   | 8x | 7x | \|\| | 5x | 4x |   |
| Eve | 8x | 8x | 6x | 6x | 7x | 5x | \|\| | 4x | 3x | (Land&Splash) and AllElse for Eve |
| Gilly | 9x |   |   |   | 8x | 6x | \|\| | 4.5x | 3.5x |   |
| Duna | 8x |   | 5x | 5x | 7x | 5x | \|\| | 4x | 3x |   |
| Ike | 8x |   |   |   | 7x | 5x | \|\| | 4x | 3x |   |
| Dres | 8x |   |   |   | 7x | 6x | \|\| | 4x | 3x |   |
| Jool |   |   | 12x | 9x | 7x | 6x | \|\| | 5x | 3.5x | (FlyAny) and AllElse for Jool |
| Laythe | 14x | 12x | 11x | 10x | 9x | 8x | \|\| | 5.5x | 4.5x | (Land&Splash) and AllElse for Laythe |
| Vall | 12x |   |   |   | 9x | 8x | \|\| | 5x | 4x |   |
| Tylo | 12x |   |   |   | 10x | 8x | \|\| | 5x | 4x |   |
| Bop | 12x |   |   |   | 9x | 8x | \|\| | 5x | 4x |   |
| Pol | 12x |   |   |   | 9x | 8x | \|\| | 5x | 4x |   |
| Eeloo | 15x |   |   |   | 12x | 10x | \|\| | 6x | 5x |   |

These changes will do a lot for stretching out your career.

-   Expect Kerbin to provide a lot more Science, but the Moons to provide less. The net result for the early game should be roughly the same.
-   Expect the mid and late game to be considerably slower.
-   Expect everything to finally scale properly.
## Utility+Misc

- Batteries were shifted to earlier nodes overall.
- Radial Parachutes shifted to a later node, advSurvivability.
- Small heat shields made available earlier, larger shields moved to thermal branch.
- Med and large TCS moved to thermal branch.
- Low-quality EC generators made available moderately sooner. Small static solar panel moved to survivability. Fuel Cell and non-retractables moved to electrics.
- Ladders moved to earlier nodes overall.
- Docking Ports and Decouplers shifted to follow the general flow of fuel tanks and engines size increases, now more granular.
- Created new "Tiny Basic Fin" part intended for 0.6m profiles. Available at Start.
##  Resource Exploitation**

01\. M700 Scanner
02\. Narrow Band Scanner
03\. Surface Scanner
04\. Mini Drill
06\. Mini Storage
08\. Mini Convertor
05\. Full Drill
07\. Full Storage
09\. Full Convertor

Resource Exploitation was stretched out in general to make progression more granular. Previously all the tech existed in only 2 nodes. It now resides across 4 nodes.
Scanning technologies become available before small inefficient extraction techs, which become available before large efficient extraction techs.