:warning:

Empty displays, all LED always turned off, no extra right click menu, module is looking "dead", [**PLEASE CLICK HERE!**](https://github.com/DomiKamu/OhmerPrems/blob/v2/README.md) (top of page).

:warning: **MacBook users:** in case the main panel isn't displayed (look as missing panel texture), please set **UI Scale** setting to **Auto** (or **100%**), and **Zoom** level to **100%**, from **View** menu. It's a not a DeXtral specific graphic issue, this bug occurs on any large module, whatever the module brand!

---

# DEXTRAL USER'S MANUAL (UNDER CONSTRUCTION)

_The DeXtral module, Aluminium model, DX7-emulated genuine LCD display **(please click the image to enlarge)**:_
![](_img/mainModule.png)

This will be the User's Manual for DeXtral module, **117HP** 6-operator algorithm-based FM (PM, phase modulation) polyphonic synthesizer voice.

:warning: This manual will be built for future v2.6.15. **As draft at the moment, and may change many times everyday!**

---

### TOPICS

- [**HISTORY**](#history)
- [**TERMINOLOGY**](#terminology)
- [**INTRODUCTION & FIRST WORDS**](#intro)
- [**MODULE SPECIFICATIONS**](#techspecs)
- [**INPUT VOLTAGE RANGES**](#inputvoltrngs)
- [**PREFERENCES**](#prefs)
- [**HOW THE MODULATIONS ARE WORKING?**](#howmodwork)
- [**POLYPHONY AND OUTPUTS**](#polyoutputs)

...below temporary draft section...

- [**MODULATION MATRIX: NOT SUPPORTED TARGETS**](#notsupptargs)
- [**MODULATION MATRIX: FAST TARGET ASSIGNMENT**](#fastassign)

---

### HISTORY<a name="history"></a>

_From English Wikipedia_: The DX7 is a synthesizer introduced by the Japanese Yamaha Corporation in 1983. It was the first successful digital synthesizer and is one of the best-selling synthesizers in history, selling more than 200,000 units.

_The Yamaha DX7 synthesizer_:
![](_img/theDX7synth.png)

Unlike other synthesizers prior the DX7, who are mostly analog synthesizers (using substractive synthesis), like the Minimoog (Moog Music), the MS-20 (Korg), the ARP 2600 (ARP Instruments), the Prophet 5 (Sequential Circuits), the Jupiter-8 (Roland), and many more, the Yamaha DX7 becomes the first affordable synthesizer using FM (Frequency Modulation) synthesis, during 1983.

**Frequency modulation** (**FM**) synthesis was developed mainly by [John Chowning](https://en.wikipedia.org/wiki/John_Chowning) since 1967.

The first synthesizer who have used the FM synthesis was the [Synclavier](https://en.wikipedia.org/wiki/Synclavier), manufactured by New England Digital Corp from 1977, via an optional FM synthesis module.

When the DX7 was introduced during 1983, the sales department of Yamaha marketed it as a **FM synthesizer**, but the engine underneath relies on **PM** (accronym of **Phase Modulation**), a very close variant to FM, but who have more stable harmonic structure, and easier to control, in particular stacked operators, and less chaotic feedback loops.

:information_source: The Yamaha DX7 synthesizer uses sine waveforms exclusively, it's the reason why PM and FM are very close.

The Yamaha DX7 was used by many famous artists, like Phil Collins, Michael Jackson, Elton John, George Michael, Sade, A-ha, Prince, Tina Turner, Whitney Houston, Chicago, Billy Ocean, Harold Faltermeyer (Beverly Hills Cop theme, Top Gun Anthem), Genesis, Bon Jovi, Madonna, Stevie Wonder, Level 42, Queen, Berlin (Take My Breath Away), Brian Eno, and more!

Both _DeXtral_ and _DeXtral Kompakt_ modules for VCV Rack 2 will attempt to recreate - as closest as possible - the essence of the DX7 synthesizer, but by using modernized technologies, in particular powerful CPUs, more memory, and improved sound quality offered by the most recent audio interfaces.

---

### TERMINOLOGY<a name="terminology"></a>

This topic explains some "unfamiliar" terms and accronyms. Most of them was used by Yamaha company for DX-family synthesizers:

- **Voice** stands for "synthesizer preset" (please do not confuse with VCV Rack 2 preset file).
- **Bank** may refer to internal memory or a specific cartridge, hosting 32 voices each.
- **SysEx** stands for MIDI System Exclusive files (.syx extension), can host a whole 32-voice bank (VMEM), or a single voice (VCED).
- **VMEM** is a particular DX7 SysEx _packed_ file format (defined by Yamaha) to store a whole 32-voice bank.
- **VCED** is a particular DX7 SysEx file format (defined by Yamaha) to store a single voice.
- **Jack** refers to connector who receive a patch cord. Also named **"port"** in VCV Rack environment.

Proprietary binary file formats provided by both _DeXtral_ and _DeXtral Kompakt_ modules, are useful to store and recall DX7 synthesizer parameters, plus **extended features** (features who are not supported by native DX7 SysEx):

- **.dexvoice** can be used to store a single-voice, including OP ON/OFF states, and its modulation matrix.
- **.dexcart** can be used to store a 32-voice cartridge (soundbank), including OP ON/OFF states, and all modulation matrices.
- **.dexsynth** can be used to store **all synthesizer settings**, including OP ON/OFF states, all modulation matrices, and global preferences.

---

### INTRODUCTION & FIRST WORDS<a name="intro"></a>

The _DeXtral_ module is the "control tower" of DX7 in the OhmerPrems ecosystem!

Despite its very huge size for an Eurorack module (117HP wide), its avantage is to propose all DX7 parameters behind your eyes, without need to navigate between ton of menus/submenus/pages... Most DX7 parameters are potentiometers (few of them are momentary buttons, to toggle a state on/off, and another one to select the LFO waveform).

This _DeXtral_ module is mainly useful to prepare your DX7 synthesizer file(s) you'll need in your project (can be single-voice files, 32-voice cartridge files, or full synthesizer files). When your sound design session is completed (and of course, saved), you'll can replace the huge _DeXtral_ module by its compact variant, the _DeXtral Kompakt_, in order to save signifiant space in your rack. Of course, you'll must open appropriate file(s), either **.dexsynth** file (single-voice), **.dexcart** file (32-voice cartridge), or **.dexsynth** file (entire synthesizer), previously made by any _DeXtral_ module. Please read [DeXtral Kompakt User's Manual](https://github.com/DomiKamu/OhmerPrems/blob/v2/docs/modules/DeXtral-Kompakt/Manual.md) for more details about this thinner module!

Also, you'll can prepare your custom DX7 soundbank or single-voice, then export it as _VMEM_ SysEx (32-voice soundbank) or _VCED_ SysEx (single-voice), in order to import it to real DX7 synthesizer (the DX7 always uses MIDI channel 1 for SysEx transfers, also, MEMORY PROTECT must be disabled prior to import), or to another DX7-compatible software capable to interpret DX7 SysEx files, like freeware [**Dexed**](https://asb2m10.github.io/dexed/), or commercial [**Arturia's DX7 V**](https://www.arturia.com/products/software-instruments/dx7-v/overview) / [**Plogue's chipsynth OPS7**](https://www.plogue.com/products/chipsynth-ops7.html).

You can consider:
- **DeXtral** (the huge module), either as voice synthesizer **AND** as full DX7 voice (sound) editor (for sound design sessions).
- **DeXtral Kompakt** module, as voice synthesizer for final production in your racks (mainly to save space!).

:information_source: _DeXtral_ module is capable to create/edit the modulation matrix, for each voice, save/load single-voice **.dexvoice** files, save/load 32-voice cartridge **.dexcart** files, and save/load full synthesizer **.dexsynth** files.

---

:information_source: _DeXtral_ module doesn't use Google's **Music Synthesizer for Android ([MSFA](https://github.com/google/music-synthesizer-for-android))** library. Also, it doesn't use IA-generated source code! All of my stuff are coming from long investigations and studies around my old Yamaha DX7 (firmware 1.8) hardware synthesizer.

:warning: _DeXtral_ module requires a license V2 keyfile in order to access to additional cartridge banks (CART 1/2/3). Without license V2 keyfile, only internal (INT) soundbank can be used, cartridges can't be reached (left button is labelled as "INOP."). I assume this restriction as very fair!

---

### MODULE SPECIFICATIONS<a name="techspecs"></a>

- Designed to operate in VCV Rack 2 (v2.6.6, or higher), "Free" and "Pro" editions.
- Width: 117HP.
- Synthesis: Phase Modulation (PM), based on sine waveforms only (like the original DX synthesizer).
- Available models (panel themes): 8 (Aluminium, Stage Repro, Cobalt, Absolute Night, Dark "Signature", Fort Knox "Signature", Oxide "Signature", and Titanium "Signature").
- DX7-emulated display, may be genuine LCD, yellow-backlit LCD retrofit, or OLED retrofit (via right click menu).
- Emulated DX7 v1.8 firmware.
- 32 algorithms (all come from the real DX7 synthesizer).
- 6 operators (each can be enabled or disabled).
- Polyphony: min. 1 channel/monophonic, max. 16 channels.
- All synthesizer settings are accessible on single panel (no DX7 menus/submenus).
- Large color OLED **touchscreen** display.
- Two multipurpose continuous encoders (above the left-side of the touchscreen).
- MONOPHONIC toggle button, with purple LED (above the center of the touchscreen).
- Two multipurpose momentary buttons (above the right-side of the touchscreen).
- LFO waveforms: triangle, sawtooth (down), sawtooth up (ramp), square, sine, sample & hold.
- Input jacks: 16 (V/OCT, GATE, VELocity, AFTertouch, PB/pitch wheel, MW/modulation wheel, RETRIGger, VOICE, CV1 to CV8).
- Frequency response: from 27.5Hz (DX7 A-1 / international A0), to 8372.018Hz (DX7 C8 / international C9).
- Band-limiting: up to [Nyquist–Shannon frequency](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem) (half of VCV Rack engine's sample rate).
- Output jacks: 9 (MASTER output, OP1, OP2, OP3, OP4, OP5, OP6, P.EG, LFO).
- Output voltage ranges: -5V to +5V (10V peak-to-peak).
- Stereo: none (all outputs are mono, but polyphonic).
- Polyphonic outputs: yes (up to 16 channels).
- Operational sample rate: minimum 44.1kHz, recommended 44.1kHz/48kHz (audio engines not yet tested vs. higher sample rates).
- DAC resolution: 24-bit high-resolution.
- Banks: 4 (named INT, CART1/C1, CART2/C2, CART3/C3), each holds 32 voices.
- Full DX7 SysEx files support (either for VMEM 32-voice banks, and VCED single-voice), as import and as export.
- Full DeXtral files support (**.dexsynth** for entire synthesizer, **.dexcart** for 32-voice cartridge, with extended features such modulation matrices and operator ON/OFF switch states - these features are not supported by DX7 SysEx).
- DX7 SysEx, **.dexvoice**, **.dexcart** and **.dexsynth** files can be imported/loaded by drag and drop (drop the file on the touchscreen).
- Bank+voice select by voltage: supported via discrete VOICE input jack (0V to +10V unipolar CV).
- 8 assignable CV input jacks (assigments via modulation matrix).
- Modulation Matrix (access via MENU button): each voice can host up to 16 modulation assignments (slots).
- Modulation sources: 12, via input jacks: VEL., AFT., MW, PB, CV1, CV2, CV3, CV4, CV5, CV6, CV7, and CV8.
- Modulation targets: 118 (most DX7 parameters). [List of not supported targets, below](#notsupptargs)
- Modulation amount: by using fader, to set from -100% (left) to +100% (right).
- Modulation behaviors: **ENABLED** (can apply an offset/amount around the parameter), or **BYPASSED** (the modulation is ignored).
- Default modulation amount: 0% (no applied offset).
- Amount reset by right-mouse button click over the fader (only when enabled): 0% (no applied modulation amount).
- [Fast target assignment](#fastassign) to create new modulation (**Not applicable for DeXtral Kompakt module!**)
- Global preferences (via dedicated screen). Access from MENU button.
- Learnable (by using V/OCT and GATE attached to an external MIDI controller) OPerator BREAKPOINT setting (per operator).
- Optional pitch split point, and virtual keyboard response part (above or below split point), adjustable from "Preferences" screen.
- Touchscreen brightness: adjustable from "Preferences" screen (by turning left continuous encoder).
- Motorized potentiometers, adjustable from "Preferences". OUTPUT LEVEL potentiometer isn't motorized.
- VCV Rack 2 Presets (.vcvm) support: Not supported (due to very huge amount of saved datas).
- VCV Rack 2 Modules Selections (.vcvs) support: Not supported (due to very huge amount of saved datas).
- Quick boot feature: on first installation in the rack, on full reset to factory (**Initialize** from right click menu, or **Ctrl+I** / **Cmd+I**).

---

### INPUT VOLTAGE RANGES<a name="inputvoltrngs"></a>

Following inputs are **mandatory** in order the synthesizer generates sounds:

- **V/OCT**: -5V (international **A0**, DX7 convention **A-1**) to +5.583V (international **G9**, DX7 convention **G8**).
- **GATE**: 0V or +10V, polyphonic (threshold is +1V to "open the gate").

:warning: The **RETRIG.** (polyphonic) input is highly recommended, because it will be used together along **OSC KEY SYNC** and/or **LFO KEY SYNC** (when enabled) DX7 parameters, in order to restart (sync.) respectively oscillators and LFO phases. Unipolar 0V to +10V, polyphonic (threshold is +1V, like GATE), acting as trigger.

Following inputs are optional. They can be used as **modulation sources** (must be assigned from modulation matrix):

- **VEL.**: unipolar 0V to +10V, can be polyphonic. Default is DX7 velocity range (0 to 100).
- **AFT.**: unipolar 0V to +10V, polyphonic. Channel aftertouch.
- **MW**: unipolar 0V to +10V, monophonic. Modulation wheel.
- **PB**: bipolar -5V to +5V, monophonic. Pitchbender wheel.
- **CV1** to **CV8**: bipolar -5V to +5V, monophonic.

---

### PREFERENCES<a name="prefs"></a>

The "preferences" are global module's settings. To access the **Preferences** screen:

- Press the labelled **MENU** button (this momentary button is located above right side of the touchscreen).

![](_img/MenuButton.png)

- From the OSD drop-down menu, select then touch **Preferences...** menu entry.

![](_img/PreferencesMenu.png)

Now it's the **PREFERENCES** screen (here showing the default factory _DeXtral_ global settings).

![](_img/PreferencesScreenV2.png)

Settings description:

**Pot. tooltips** checkbox allows to display custom tooltip when the mouse cursor flies over related DX7 potentiometer. This feature is useful when the module can't be seen entirely (screen resolution less than 1920x1080, or by using important zoom factor who hide the touchscreen).

**Enhanced velocities (0~127)** checkbox, when checked (factory default), permit to use full velocity range (0 to 127), instead of limited 0~100 by the real DX7.

The group of six checkboxes **OPERATOR OUTPUT: AMP. EG (ENVELOPE)**, one checkbox per operator, set the role of **operator's discrete output**.

When checked (default factory), the amplitude envelope (AMP. EG) is sent to the relevant OP OUTPUT (0V ~ +10V normalized). Instead, when unchecked, the operator sine waveform (prior phase modulation) is sent to the relevant OP OUTPUT (-10V ~ +10V normalized). Amplitude envelope or sine waveform can be used as source voltage for other module.

Whatever the given role to individual OP OUTPUT, RGB LED along each output jack indicates the operator behavior, following this colorscheme:

- Green LED if the operator is enabled (by its ON/OFF switch), and the operator is a carrier (who feeds the audio directly to output bus).
- Red LED if the operator is a carrier, but disabled by its ON/OFF switch.
- White LED if the operator is enabled (by its ON/OFF switch), and the operator is a modulator, who modulates another operator(s).
- LED is turned off is the operator is a modulator, but disabled by its ON/OFF switch.

:information_source: Carrier and modulator operators are defined by the algorithm.

**Middle C = C3 (DX7 convention)** checkbox permits to define the "name" of the **middle C** note (261.64Hz @ ratio 1, no detune) as **international C4** (when unchecked), or by following the **DX7 "C3" convention** (defined by Yamaha), when checked. The module's firmware adjusts the octave shift automatically only for displays (OP BREAK POINT) and MIDI learning features (OP BREAKPOINT, split point). Unchecked by default to follow international C4 (like VCV Rack 2 does).

:information_source: Dexed VST3/CLAP/AU plugin follows the DX7 convention (C3) for the middle C note (261.64Hz @ ratio 1, no detune). From your DAW, when you play C4 note from your MIDI controller, Dexed plugin highlights C3 (as green color) on its virtual keyboard (instead of C4).

**KEYBOARD SPLIT & RESPONSE "PART"** section is useful to set a custom **split point** (related to attached MIDI controller). The checkbox alongside indicated note, by default C4 (or C3 if the middle C follows the DX7 convention, as explained just above), when checked, activate the **split mode**. In this case, **LOWER** option button indicates if lower keys (notes) below the split point are processed (keys above the split point are ignored by the module), or _a contrario_, **UPPER** option button if upper keys above the split point are processed (in this case, keys below the split point are ignored by the module). You can choose the split point (note) either by touching left and right arrows surrounding LEARN button (to select previous or next semitone), or by using learning feature via your attached MIDI controller by touching the **LEARN** button.

:warning: Learning feature is possible while both **V/OCT** and **GATE** input jacks are connected!

This feature may be useful in case you'd like reproduce the DX1 synthesizer as "split mode" (bi-timbrality), by using two DeXtral / DeXtral Kompakt instances, one replying on lower keys, other replying on upper keys.

You can adjust the touchscreen's brightness by turning the labelled **BRIGHT.** continuous encoder (left encoder, above left side of the touchscreen). Counter-clockwise rotation reduces the touchscreen's brightness, clockwise rotation increases it:

![](_img/BrightEncoder.png)

The DeXtral module is using motorized potentiometers. All DX7 parameters based on potentiometer (except **LEVEL** near main output jack) are motorized, so you can adjust the rotation speed by using the labelled **MOTORZ** (motorized) continuous encoder (right encoder, above left side of the touchscreen). During adjustment by the encoder, a _speed demonstration_ is run by OP1 EG potentiometers moves, in order to give you an idea about the choosen motorization speed. The motorization setting is saved along autosave, .vcv patch files, and **.dexsynth** (entire synthesizer) files.

![](_img/MotorzEncoder.png)

:information_source: When done, to exit the Preferences screen, press the labelled **FINISH** button (same than **MENU** button), or touch any potentiometer!

---

### HOW THE MODULATIONS ARE WORKING?<a name="howmodwork"></a>

Due to optimized C/C++ algorithms (in order to reduce CPU load), the modulations process is:

- Active modulation stands for assigned modulation who have defined source, defined target, behavior set as **ACTIVE**, and connected source input jack. Otherwise the modulation is ignored (not processed by the module's firmware).
- Active modulation(s) for related DX7 parameter (potentiometer) **glows its purple small LED** located top-right side of the potentiometer.
- All active modulations are processed every 8 DSP frames (instead of realtime).
- Modulations are always relative to raw DX7 parameter (kind of offset). All are used when ACTIVE (cumulative), from top to bottom.
- In accordance with **VCV MIDI-CV** module: **VEL.** (velocity), **AFT.** (aftertouch), and **MW** (modwheel) inputs support polyphonic voltages.
- In accordance with **VCV MIDI-CV** module: **PB** (pitchbender), and **CV1** to **CV8** inputs don't support polyphonic voltages.
- Except for **PB**, and **CV1 to CV8**, it's highly recommended to use the same source module (to avoid possible polyphony channel disagrees).

---

### POLYPHONY AND OUTPUTS<a name="polyoutputs"></a>

The main (master) synthesizer output is always monophonic (one channel), also "mono" (the real DX7 synthesizer wasn't stereo).

All other outputs, like **OP EG ENVELOPE**, **OP EG WAVEFORM**, **P.EG** and **LFO**, can be polyphonic (up to 16 channels), the number of channels is depending the polyphony applied on either **V/OCT**, **GATE**, **VEL.**, **AFT.** and **RETRIG.** input jacks (always the greatest number, if sources come from different modules).

---
---
---

## DRAFT

The DeXtral module can host 4 banks at the same time, named **INT**, **CART1**, **CART2**, and **CART3**. Each bank hosts 32 voices:
- **INT** (as internal memory).
- **CART1** (displayed **C1.**).
- **CART2** (displayed **C2.**).
- **CART3** (displayed **C3.**).

---

When you bring a fresh DeXtral module in your rack (from module browser), or after **Initialize** command from right click menu, or via **Ctrl+I** keys shortcut (**Command+I** on MacOS X computers), the internal memory (INT) and all three cartridges (CART 1, CART2, and CART3) are filled by "INIT" voices.

However, you can download (and extract anywhere you'd like) two whole synthesizer binary files with prefilled banks (**.dexsynth** files).

First **.dexsynth** file is using respectively **Rom1a** (to **INT**ernal memory), **Rom1b** (to **CART**ridge 1), **Rom2a** (to **CART**ridge 2), and **Rom2b** (to **CART**ridge 3). Selected voice is BASS 1, as INT 1 (internal memory, voice number 1).

Second **.dexsynth** file is using respectively **Rom3a** (to **INT**ernal memory), **Rom3b** (to **CART**ridge 1), **Rom4a** (to **CART**ridge 2), and **Rom4b** (to **CART**ridge 3). Selected voice is FLUTE 1 (also as INT 1, the first voice of the bank).

All modulation matrices are empty.

You'll can assume these factory **.dexsynth** files can be a good start point for your projects who are using one or many DeXtral synth voice module(s), without effort.

:warning: **Due to very large amount of saved datas (approx. 300 kilobytes in "json", for full synthesizer), both DeXtral and DeXtral Kompakt modules don't support VCV Rack 2 Presets (.vcvm files) nor modules selections (.vcvs files).** Unfortunately it's due to VCV Rack 2 technical limitation. Both modules are using binary packed files to hold datas in saves, instead!

---

### MODULATION MATRIX: NOT SUPPORTED TARGETS<a name="notsupptargs"></a>

Following DX7 parameters can't become a possible modulation target:

- Current ALGORITHM.
- MONOPHONIC toggle switch.
- PORTAMENTO toggle switch (**not yet designed/implemented**).
- GLISSANDO parameter (**not yet designed/implemented**).
- OP SWITCH (operator on/off toggle buttons).
- OP MODE (RATIO/FIXED toggle buttons).
- OP BREAKPOINT potentiometers (displayed as "BREAK POINT=" on DX7-emulated LCD/OLED display).
- OP L. CURVE potentiometers.
- OP R. CURVE potentiometers.
- LFO KEY SYNC toggle button.
- OSC KEY SYNC toggle button.
- LFO WAVEFORM selector button.
- EG BIAS (**not yet designed/implemented**).
- Global settings (from "Preferences").

---

### MODULATION MATRIX: FAST TARGET ASSIGNMENT<a name="fastassign"></a>

To do a **fast assignment** of DX7 parameter as "target" into a new modulation slot (from _DeXtral_ module exclusively):

- Place the mouse cursor over the DX7 parameter (related potentiometer) you'll want to assign as new modulation target.
- Press & hold the **Tab** key: the **fast blinking purple small LED** (alongside the potentiometer) confirms the selected DX7 parameter.
- Touch the potentiometer (left-mouse button click) to create the new modulation, by using the selected DX7 parameter as modulation target.

By doing this action, the module's firmware adds a new modulation "slot" (this operation is ignored if the limit of existing modulations - 16 - was previously reached), then the **Modulation Matrix** screen is automatically invoked. Added modulation is always located at the bottom of the display (the lastest who have a touchable red cross icon). The selected DX7 parameter is defined as modulation target (instead of empty if you had used the touchable green "+" icon), modulation behavior is set to **ACTIVE** by default, amount is set to 0%, but the fader stays grayed while the modulation source is not defined. Then, you'll must define the modulation source (one of the input jack at the left side of the module), adjust the behavior of the modulation as required (choices are **ACTIVE**, or **BYPASSED**), then the amount of the modulation (via the fader).

In case of the mouse pointer "leaves" the potentiometer area, the Tab key action is automatically disarmed (no more fast blinking LED), so please retry the process explained just above!

:warning: Please read [MODULATION MATRIX: NOT SUPPORTED TARGETS](#notsupptargs) above, concerning non supported modulation targets!
