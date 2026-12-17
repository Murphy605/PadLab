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

By this point, rather than calling PadLab a motion driver, it made more sense to call it a full controller customization tool. For the exact changes in each version, see the [public releases](https://github.com/Murphy605/PadLab/releases). There is no need to recite the changelog here again. Between public releases, internal 0.1.1–0.1.2 improved localization, calibration prompts and installer maintenance; 0.2.0–0.2.5 introduced tilt, gyro mouse, gyro stick, unified activation, motion bindings and physical-stick composition; 0.3.0–0.3.5 brought tuning, rapid trigger, live previews, four-direction mapping, macros and sharing together; 0.4.1 introduced dark mode and redesigned the light theme. Those internal milestones remain in the [historical version log at v0.5.1](https://github.com/Murphy605/PadLab/blob/v0.5.1/docs/PROJECT_HISTORY.md).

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

AME is the motion-data processing part of the project, not the entirety of PadLab. Existing technologies such as WinUSB and ViGEm provide the foundation for device access and virtual controller output. For information about the project's AI-assisted development approach, division of responsibilities, and third-party technologies, see the [Development Notes](../technology/TECHNOLOGY.md).

As for whether other controllers will be supported, that is a story for another time.

The original question was answered a long time ago. Can the D10 use six-axis motion controls on PC? Yes.

I may have over-researched the answer just a little.

## 13. Another archaeological dig: X01

The previous section said that support for another controller was a story for another time. That time arrived rather quickly. EasySMX sent me X01 test hardware free of charge, so my research desk finally held something other than a D10. Thanks to EasySMX. The shovel was back in business.

The first question was not how to move the D10 driver over, but whether it needed to move at all. X01 already used XInput, with native Windows paths for ordinary input and vibration. The solution retained xusb22, read the selected physical reports directly, isolated native input with HidHide and emitted virtual controller output through ViGEm. D10 kept its existing WinUSB path. There was no reason to tear out a working driver just to make both devices look architecturally identical.

## 14. Five buttons that refused to show up

Ordinary buttons worked, but what about M and M1–M4? The ordinary XInput API does not expose their report data. And so the investigation went all the way back from Windows to controller firmware.

Research on the test unit on December 7 confirmed that a compatible BR25 firmware modification could expose all five special buttons independently in physical reports. That capture showed a report rate close to 1,000 Hz. The later direct XUSB reading path meant that users would not need to keep a capture tool running alongside PadLab.

This work benefited from [kagaimiq's jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) for protocol research, communication and loader resources, and from JieLi Technology's public [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK). With D10 I had dug into the receiver. This time I had gone straight into the controller.

## 15. Two controllers, but Windows says there is one

During the two-device identity observations on December 11, something interesting happened: two X01 units with the same USB serial appeared as only one corresponding USB root device in Windows. With different serials, repeating the connection stages allowed the two physical units to appear independently.

The X01 firmware tool therefore assigns a random eight-digit USB serial as well as exposing the special buttons. Random does not mean globally unique, and collisions are not mathematically impossible. Restoring factory functions removes the patch and restores the reference serial; repatching can produce a new device identity.

Getting this tool into users' hands took several iterations too. The released V1 separates backup, identification and preparation, user confirmation, flashing and readback, packaged as a standalone EXE. Early forward patching received real-device feedback; the final wrapper does not yet have complete acceptance records for restoration and repatching. The standalone V1 has since been superseded by PadLab Firmware Tool v0.1.0; see the [Firmware Guide](../guides/FIRMWARE.md) for the current workflow.

## 16. From one controller to many

PadLab used to manage one D10. Now X01 had arrived. If the program still pretended that a PC could only ever have one controller, the next device would mean rewriting everything again.

Internal v0.4.3 development on December 9–10 separated registration, runtimes, profiles and mappings by physical device. D10 kept Device Setup while X01 gained explicit takeover and release. The interface followed: the selector switches devices, device management shows serials and offers identification and removal, and each model gets its own available controls and artwork. Profiles remain independent unless users choose to share them.

At the same time, button, stick and trigger mappings got separate entry points, curve nodes became draggable, and profiles gained their own icons, colors and images. There was more software, but users should not have to learn the architecture just to change a button on their second controller.

## 17. Producing a thousand pieces of garbage per second

Internal v0.4.4 focused on reliability and performance. The X01 input loop ran about a thousand times per second. The R4 diagnostic found a fixed 1,088 bytes allocated per frame: over 32 million bytes of temporary allocations in the roughly 30-second measured stage. The controller was not generating garbage. The program was preparing a state snapshot on every frame, even when nobody asked to see it.

R5 changed one thing: create snapshots on demand. The corresponding probe recorded 30,704 frames in its measured stage, all with zero fixed per-frame allocation. UI or diagnostic consumers can still allocate objects on demand, and no end-to-end game latency was measured. It did not mean PadLab suddenly stopped using memory; this particular loop simply stopped constructing an unnecessary snapshot every frame.

Finally R6 cleaned up the remaining generic D10Motion project and assembly names to PadLab. The name finally matched the cover. :)

## 18. 0.4.5: genuinely more than one D10

On December 11, 2026, [v0.4.5](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5) became the public release combining internal v0.4.3 and v0.4.4 work, with manual profile locking for individual devices. The existing D10 features remained; X01 could join via wired XInput with special-button support on compatible firmware. Multi-device management and two independent firmware tools became major parts of this release.

The original question remains: can D10 use motion controls on PC? Yes. Somewhere along the way another question arrived: can an X01 without motion controls use PadLab too? Now that has an answer as well.

As for the next controller... I won't jinx it.

## 19. Getting both wired and wireless transport to 1 kHz

0.4.6 was just a small English wording cleanup for things like keyboard and macro controls. Then I went back to the D10 receiver: ordinary input was already running on EP81, so why were motion and M buttons still queueing up on EP0? The old V0.5ae shared a request budget of around 330 Hz between two control requests. The idea for 0.5.0 was not to make AME smarter, but to carry all three kinds of data in the same report.

That became wireless V0.61. Ordinary reports remain 20B; takeover probes with 5D, switches to 34B with 5E, and switches back on release. Motion and M data arrive at the PC alongside ordinary input, with measured host transport near 1 kHz. Somehow wireless was now faster than the old wired EP83 path at around 500 Hz. :) That is USB transport, not a guarantee of a fresh physical IMU sample every millisecond.

Naturally, another archaeological dig arrived. The [Issue #2](https://github.com/Murphy605/PadLab/issues/2) reporter had flashed official 251027 on a newer D10, after which motion no longer worked normally. My older unit did not have that problem; an even earlier `11C0:5506` firmware had EP83 but delivered no valid motion/M data. I bought a newer unit, read the factory flash and found the 260610 base. Controller V0.1, based on it, brought 34B transport to wired USB, verified on old and new samples while retaining the legacy paths.

Then came a practical question: D10 controller, D10 receiver, X01 — was every new archaeological dig going to need its own tool? The two older utilities and the new wired route became the standalone C# / WPF PadLab Firmware Tool 0.1.0. The two controller routes read and flash through their respective loaders; the receiver route generates a modified official updater. FT original code, including Receiver Core, uses GPL-3.0-only.

0.5.1 also refined independent stick input/output, offline removal and diagnostics. Neither 0.4.6 nor 0.5.0 was separately released; [v0.5.1](https://github.com/Murphy605/PadLab/releases/tag/v0.5.1) was published on December 17, 2026, bringing the work together.

That day the [Issue #2 reporter](https://github.com/Murphy605/PadLab/issues/2#issuecomment-7804166359) confirmed calibration and motion activation on both wired USB and 2.4 GHz with V0.1, and both receiver V0.5ae and V0.61 worked. V0.61 felt faster to him, though he had not yet played a game or submitted an independent rate measurement. At least the controller that started out unable to use motion could use it in PadLab again.

---

## References

- [Neverness to Everness developer communication (April 28, 2026; Chinese)](https://www.bilibili.com/opus/1196177602021163024)
- [Neverness to Everness Version 1.1 "Dreamwalk Corridor" update notes (May 27, 2026; Chinese)](https://yh.wanmei.com/news/gamebroad/20260527/262373.html)
- Reddit community discussions: [Persistent vehicle steering](https://www.reddit.com/r/NevernessToEverness/comments/1t0dtbb/vehichle_constantly_turning_when_using_gamepad/) · [Vehicle joystick deadzone and swerving issues](https://www.reddit.com/r/NevernessToEverness/comments/1tgopkw/anyone_elses_vehicles_started_to_randomly_swerve/)
- [PadLab Issue #1: Wireless special-button compatibility](https://github.com/Murphy605/PadLab/issues/1)
- [PadLab public releases](https://github.com/Murphy605/PadLab/releases)
- [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) · [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK)

The early technical parameters and test results in this document record historical development. They do not directly represent current-version performance or the behavior of every hardware unit. External references concerning NTE are included only to show that similar symptoms were not isolated incidents, not to establish the specific cause of the problem within the game.
