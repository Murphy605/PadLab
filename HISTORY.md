# PadLab Development Journey

Language: [简体中文](HISTORY.zh-CN.md) | **English**

First, a warning: if this were actually a short introduction, there would be no need for this development history. If you would rather skip the rambling below, all you need to know is this:

**I originally just wanted six-axis motion controls on an EasySMX D10 under Windows. Somewhere along the way, I "accidentally" ended up digging through the controller, receiver, wireless protocol, motion algorithms, calibration, driver switching, input mapping, profiles, macros, diagnostics, and an entire engineering validation system.**

Great. You have finished reading this document. You may close the tab now. :)\
Still here? Fine. From the beginning.

## 1. The Beginning: May the Anemo Archon Bamboozle You

The D10 started out as a birthday present to myself. It looked good, fit larger hands, had motion controls, and was cheap second-hand. I wanted to use the controller itself as a steering wheel for racing games. Before it even arrived, I discovered one tiny detail: yes, it has six-axis motion hardware, but officially that feature was reserved for the Nintendo Switch (or, as the joke goes, a very expensive educational device). Moral of the story: read the product page properly.

During some highly productive doomscrolling on Bilibili, I found someone using Switch mode over Bluetooth to get motion input working on PC. Unfortunately, although the D10 has physically analog triggers, ZL/ZR become digital as soon as it enters Switch mode. For driving, that leaves you with two pedal positions: weld the accelerator to the floor or snap the brake pedal in half.

At this point my inner Ork kicked in: maybe, just maybe, making my own driver would not be that difficult? Well, may the Anemo Archon bamboozle you.

## 2. Where the Dream Began

In July 2026, the earliest D10 project used a KMDF / IOCTL kernel-driver architecture, with Windows Test Mode enabled during development. From P0.1 through P0.7a, the first generation of motion steering gradually took shape, with early implementations of complementary fusion, bad-sample protection, VelocityLead, TrajectoryGate, VibrationGuard, and stick mapping.

Technically, that approach could continue. The real problem was how to distribute it to other people. Asking every user to enable Windows Test Mode just to use a controller was hardly reasonable, and publicly distributing a custom kernel driver meant dealing with driver signing. Thus, my abundant enthusiasm came face to face with my decidedly less abundant wallet. The question became: **Could I just throw my own kernel driver out of the window?**

On July 17, P0U became the main development line. Device communication moved to WinUSB, the main processing logic moved into user mode, and ViGEm provided virtual Xbox 360 controller output that games could recognize. The existing motion algorithms were not thrown away; what changed was the underlying device-access architecture.

The trade-off was having to deal with device-driver switching. Looking back after wireless support, input mapping, and macros were added, that decision saved quite a few headaches. Getting wireless to work, however, meant digging up an entirely different grave.

## 3. 2.4 GHz: Digging Up the Receiver

Once wired mode worked, 2.4 GHz was the obvious next target. Wired motion was available through EP83, so surely the wireless path had not magically eaten the motion data? Never trust a bard.

Testing showed that the wireless side had no corresponding EP83 path. Out came Ghidra, and the receiver firmware became an archaeological dig. There was even a little side quest: the firmware itself was encrypted. I originally planned to find the key, but brute-force lockpicking turned out to be faster.

On July 28, V0.5ad, the first modified receiver firmware capable of exposing wireless motion data, was ready. The existing normal input and rumble paths remained intact, while motion could be read through the newly added private `C0/5A` path. The celebration did not last long, though: where were M, M1, and M2?

The archaeological shovel came out again the next day. V0.5ae retained `C0/5A` and added `C0/5C`, mirroring part of the raw RF data received by the receiver so the special buttons could be located within it. By August 1, the basic wireless P0U path was complete:

| Path | Purpose |
| --- | --- |
| EP81 | Normal button, stick, and trigger input |
| C0/5A | Six-axis motion data reads |
| C0/5C | RF data mirror and special-button parsing |
| EP02 | Sending rumble commands to the device |

An earlier `xusb22 + filter` approach did not become the production design. Both wired and wireless modes eventually adopted WinUSB device access, user-mode processing, and ViGEm virtual controller output.

Wireless motion, normal input, special buttons, and rumble were finally connected. The next question immediately followed: how fast was any of this actually running?

## 4. 200 Hz, Except Not Quite 200 Hz

Wired and wireless behave differently here. In historical tests, wired EP83 reports arrived at close to 500 Hz. Motion and M/M1/M2 were carried in the same report: everyone was riding the same bus, so nobody had to fight over polling bandwidth.

Wireless had a smaller budget. `C0/5A` and `C0/5C` share the polling budget of the private EP0 path. The measured ceiling at the time was approximately 333 Hz, and the actual scheduling budget eventually settled on 330 Hz.

I tried 205 / 125 and 200 / 130, and even made a version that allowed users to adjust the split themselves. Eventually, there was no reason to make it that complicated, so the ratio became 3:2:

```text
Motion - M - Motion - M - Motion
```

Five slots per cycle, 66 cycles per second:

- Motion: 66 × 3 = 198 Hz
- Special buttons: 66 × 2 = 132 Hz

The numbers 198 / 132 may look a little odd, but the schedule is actually neater than the earlier round-number schemes. These frequencies are target read rates for the communication paths, not the sensors' internal sampling rates, and they do not guarantee a distinct new sample on every read.

The wireless scheduling problem was solved, but something even more absurd had also turned up along the way. The receiver was innocent this time. The software had done it to itself.

## 5. 200 Hz In, 67 Hz Out

During a hardware diagnostic on August 4, 2026, the wireless motion source was running at close to 200 Hz, but samples were reaching fusion at only around 67 Hz.

The cause turned out to be quite simple: the program stored only the latest sample, and MotionLoop periodically woke up to read it. The device delivered a new sample approximately every 5 ms, while the fusion thread was nominally polling every 10 ms and, under the Windows scheduling behavior at the time, often slept for around 15.6 ms. The result:

```text
Frame 1 arrives (I sleep)
Frame 2 arrives (I sleep)
Frame 3 arrives (REAL SHIT?)

Thread finally wakes up: oh, Frame 3.
Back to sleep.
```

The first two frames had already been overwritten by the new "latest sample." Wireless was not running at 67 Hz; the software was eating 200 Hz and producing 67 Hz.

On August 5, Final1n-Fix1a replaced this path with a FIFO queue and event-driven processing:

```text
New sample → FIFO queue → AutoResetEvent wake-up
           → Dedicated fusion thread → Process in order
```

Samples could now queue as they arrived. If Windows decided the thread needed a nap, the thread could process the waiting samples when it woke up instead of seeing only the last one. Timing calculations also switched to using the `SourceQpc` recorded for each sample, rather than pretending the scheduler's wake-up time was the time the sample was produced.

Wireless received the change first, and P0.8 subsequently moved wired mode onto the same processing architecture. Around this point, the big lump of code I called "the motion steering algorithm" also started developing clearer boundaries.

## 6. AME: The Controller Started Playing Too

With high-rate data finally reaching the processing pipeline, another problem became more noticeable: **the controller itself was playing the game.** Periodic vibrations from the rumble motors enter the gyroscope signal. Hit something in a game or drive over a curb, and the sensor sees both the player's actual movement and the controller buzzing away on its own.

Early versions already included protections such as VibrationGuard. In P0.8, Beta1 introduced `AdaptiveMotorInterferenceCanceller`. Rather than taking the "rumble on, gyro clocks out" approach, it attempted to identify periodic motor interference in the gyroscope signal and subtract it. The early implementation focused primarily on interference around 18–45 Hz and could track two dominant interference frequencies.

Unfortunately, humans also move the controller. If the model gets too enthusiastic and subtracts the player's input as noise, we might as well turn motion controls off. A slower reference for human motion was therefore introduced, allowing interference learning to pause when obvious hand movement was detected.

As timing, abnormal-sample handling, trajectory evidence, smoothing, and interference suppression accumulated, this code no longer looked like a simple steering-wheel algorithm. Beta2 separated generic motion processing from `SteeringFusionEngine` and named it `AdaptiveMotionEngine`, or **AME**. (Ahem. Absolutely not because I can never remember the full name.) The division of responsibilities became:

```text
AdaptiveMotionEngine
    ↓
Process raw motion data

SteeringFusionEngine
    ↓
Interpret processed motion as steering
```

AME did not suddenly spring out of a rock. Much of its underlying logic already existed in the July P0.x builds. The important change in Beta2 was that generic motion processing was no longer tied to one specific use of motion input.

On August 9, FreshnessGuard began addressing another wireless issue: two consecutive identical gyroscope readings might be new observations, or they might simply be repeated reads of the same RF data. An identical value does not automatically count as another vote. By this point, the early AME core was largely in place.

## 7. October: I Tried to Take a Break. NTE Had Other Plans.

After digging a little too hard throughout August and September, my plan for October was to enter a state where at least one of us, the code or me, was still running. Taking a break meant playing games under the respectable excuse of product testing. That was how Neverness to Everness (NTE) entered the story.

The first time I tried driving with motion controls, I noticed that the car would sometimes keep drifting to one side after I steered and released the controller. My first reaction was simple: great, I broke the driver again.

So I tested centering, deadzones, fixed LX values, and output logs. I even made an `XInput Readback Probe` to check the virtual controller state that Windows was reading. Official announcements and community reports suggested that similar steering problems were not isolated incidents. However, other people having problems did not prove that I did not have one.

Eventually I remembered something: after all that work on motion steering, I had never seriously tried the normal stick. I disabled motion input, took AME and the gyroscope out of the equation, nudged the left stick slightly left, and slowly released it to its mechanical center. Pop. Straight into the next ZIP code again.

At the very least, that particular behavior could no longer be used as direct evidence against the motion algorithm. The earlier debugging was not wasted, either; the boundaries between the IMU, AME, ViGEm, and XInput became much clearer.

The biggest lesson was to figure out whose problem it actually is before trying to fix it. Otherwise, you end up with: **Game's sick. Driver gets the medicine.**

## 8. Full Attitude Is Not Steering Angle

The NTE investigation could be put aside, but the motion stack still had genuine problems of its own. Early motion steering assumed that the controller was held reasonably level. In full three-dimensional motion, however, pitch, roll, and yaw can change together, and the sensor coordinate frame rotates with the controller.

At the end of September, a 15-pose three-axis hardware calibration process was added to refit the accelerometer offsets and scales. At least make sure the ruler is not bent before using it to measure attitude.

S4.1 subsequently explored several approaches to three-dimensional steering, including adjusting full attitude, working with quaternion gauge, and independently integrating SteeringPhase. Some looked promising in limited tests, only to fall apart on real hardware or under larger attitude changes. One important conclusion survived: **full 3D attitude and steering-wheel angle are not the same thing.**

On October 31, S4.2 A0 separated the two: the 3D observer continued estimating full attitude, while steering was calculated separately from the projection relationship between the fused gravity direction and the calibration reference. This approach survived. As for REV3, REV5, and REV6, their graves are still in the internal archaeology archives. No need to give each one a guided tour.

October was supposed to be my month off. Instead, I got sensor calibration, quaternions, three-dimensional steering, game-input debugging, and a few algorithm branches to bury. Strictly speaking, I was quite bad at taking October off.

## 9. November: Cleaning Up the House

In November, the project started looking more and more like normal software. Then I discovered that normal software could be pretty annoying too. Calibration needed to be saved and restored, research tools needed to become workflows that ordinary users could complete, and profiles, input mapping, keyboard and mouse output, macros, automatic switching, and diagnostics all needed consistent management.

WinUSB also carried a debt dating back to July: how to switch between PadLab and the original device driver, and how to recover if the switch failed. What began as scripts gradually became proper Device Setup, rollback, and Emergency recovery workflows.

The test system went through a similar evolution, growing from a few scripts into an entire engineering validation system before going on a diet itself. The biggest lesson Gate taught me was probably this:

**All green means you answered every question in the test correctly. If the test itself is wrong, you can still score 100%.**

REV5 passed automated engineering checks and still lost to real hardware. From then on, engineering test results and actual hardware behavior were evaluated separately rather than treated as the same thing.

The public-distribution approach for receiver firmware was also settled during this period. Instead of distributing modified copies of official firmware directly, a standalone Receiver Firmware Patcher would let users obtain the official file themselves and generate the patched version locally. The research project that I had originally intended to use only for myself was finally becoming ready for public release.

## 10. PadLab Goes Public

On November 25, 2026, [PadLab v0.1.0](https://github.com/Murphy605/PadLab/releases/tag/v0.1.0) was publicly released. All that archaeology since July had finally produced something that other people could download and install.

On November 28, [v0.2.5](https://github.com/Murphy605/PadLab/releases/tag/v0.2.5) expanded the uses of motion input. Alongside Tilt Control, it introduced Gyro Mouse, Gyro Stick, and independent Motion Bindings. The reason for separating AME from steering logic was beginning to show in actual product features.

On November 30, [v0.4.0](https://github.com/Murphy605/PadLab/releases/tag/v0.4.0) added stick and trigger tuning, four-direction mapping, further macro-editing improvements, and profile sharing, alongside a dedicated PadLab logo.

On December 2, [v0.4.2](https://github.com/Murphy605/PadLab/releases/tag/v0.4.2) was released, adding rumble tuning, light and dark themes, and further compatibility fixes and internal cleanup.

By this point, rather than calling PadLab a motion driver, it made more sense to call it a full controller customization tool. For the exact changes in each version, see the [Project History](docs/PROJECT_HISTORY.md). There is no need to recite the changelog here again.

## 11. One Controller Cannot Answer Every Question

Before v0.4.2 was released, [Issue #1](https://github.com/Murphy605/PadLab/issues/1) on GitHub reopened the wireless-protocol excavation site from late July. [@diniskss](https://github.com/diniskss) found that the affected D10's normal inputs and motion worked in 2.4 GHz mode, but M, M1, and M2 were not detected.

The contributor tested the hardware with an independent WinUSB reader and provided raw RF data, source-code analysis, and possible solutions. The analysis revealed that the states of all three buttons were actually present at byte index 13 (zero-based) of the `C0/5C` data. PadLab had been reading them from other locations.

Initially, automatic detection of different protocol layouts or a manual layout selector were considered. However, going back through my own captures from late July revealed something more interesting: byte index 13 also carried special-button information in the original layout.

After further targeted hardware tests, the solution was to parse the field shared by both known layouts. No additional protocol selector or reflashing of the V0.5ae receiver firmware was needed. Something buried in July was dug up and changed again in December.

This also made it clearer to me that results obtained from a single controller do not necessarily represent every unit of the same model. Thanks to diniskss for providing real data and technical analysis.

## 12. So What Is This Thing Now?

From the earliest motion-steering experiments to PadLab today, three broad layers have emerged:

```text
Device access and protocol handling
        ↓
Motion processing and input logic
        ↓
Profiles, mappings, macros, tuning, and user interface
```

AME is the motion-data processing part of the project, not the entirety of PadLab. Existing technologies such as WinUSB and ViGEm provide the foundation for device access and virtual controller output. For information about the project's AI-assisted development approach, division of responsibilities, and third-party technologies, see the [Development Notes](docs/DEVELOPMENT.md).

As for whether other controllers will be supported, that is a story for another time.

The original question was answered a long time ago. Can the D10 use six-axis motion controls on PC? Yes.

I may have over-researched the answer just a little.

---

## References

- [Neverness to Everness developer communication (April 28, 2026; Chinese)](https://www.bilibili.com/opus/1196177602021163024)
- [Neverness to Everness Version 1.1 "Dreamwalk Corridor" update notes (May 27, 2026; Chinese)](https://yh.wanmei.com/news/gamebroad/20260527/262373.html)
- Reddit community discussions: [Persistent vehicle steering](https://www.reddit.com/r/NevernessToEverness/comments/1t0dtbb/vehichle_constantly_turning_when_using_gamepad/) · [Vehicle joystick deadzone and swerving issues](https://www.reddit.com/r/NevernessToEverness/comments/1tgopkw/anyone_elses_vehicles_started_to_randomly_swerve/)
- [PadLab Issue #1: Wireless special-button compatibility](https://github.com/Murphy605/PadLab/issues/1)
- [PadLab public releases](https://github.com/Murphy605/PadLab/releases)

The early technical parameters and test results in this document record historical development. They do not directly represent current-version performance or the behavior of every hardware unit. External references concerning NTE are included only to show that similar symptoms were not isolated incidents, not to establish the specific cause of the problem within the game.
