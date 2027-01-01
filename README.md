# EF86 (6267) SPICE Model for Low Plate Voltage (Va) and Screen Grid (G2) Current

**English** · [Português (Brasil)](README.pt-BR.md)

[SPICE model](ef86_diego.lib) · [Try it in ngspice](#try-it-in-ngspice)

## Where did the current go?

I dropped the plate voltage of an EF86 from 50 V to 10 V in ngspice. Both times, the cathode current came out to about 307 µA. If I’d stopped there, I’d have missed the interesting part.

**The screen grid current more than doubled.**

| Plate voltage (Va) | Plate current (Ia) | Screen grid current (Ig2) |
|---|---:|---:|
| 50 V | 242 µA | 65 µA |
| 10 V | 172 µA | 135 µA |

These are low-voltage model predictions that still need a bench check. I held G1 at −0.86 V and G2 at +28 V. All voltages are relative to the cathode.

## Why I built this model

I wanted to feed part of an amplifier’s output back to the screen grid of an EF86 pentode. In my circuit, a resistor feeds the screen. When the screen collects more electrons, the voltage drop across that resistor increases. That changes the very voltage I’m using to control the tube.

So I had a question. **If I know the cathode current, how much of it reaches the plate and how much goes to the screen?**

## Clues in old tube manuals

I went back to the 1959 RCA Receiving Tube Manual. Optical character recognition made the scanned pages searchable. Getting numbers out of the graphs took a different kind of work. I had to trace the curves point by point.

I catalogued 37 curves in the [Philips data sheet](https://frank.pocnet.net/sheets/030/e/EF86.pdf). Some of the most useful low-voltage plots had a catch. With the EF86 wired as a triode, the plate and screen are tied together, so the graph gives their combined current.

[Tesla](https://tubedata.jp/sheets/183/e/EF86.pdf#page=9) plotted the two currents separately on pages 9 and 11. I got 431 data points from those two pages. The catch this time? Tesla held the plate at 250 V. I wanted to know what happens at a few tens of volts.

I brought the data together in MATLAB, fitted the equations and exported the model to SPICE. With both plate and screen at low voltages, the current split is an extrapolation. If you have an EF86 on the bench, I’d love to see how the two currents compare with the table above.

## Try it in ngspice

Save this as `test.cir` next to [ef86_diego.lib](ef86_diego.lib) and run `ngspice -b test.cir`. Then change `50` to `10` on the `VA` line and run it again.

```spice
EF86 - operating point
.include ef86_diego.lib
VA plate 0 50
VS screen 0 28
VG grid 0 -0.86
X1 plate screen grid 0 EF86_DIEGO
.op
.print op i(VA) i(VS) i(VG)
.end
```

Compare the first two current columns. ngspice reports a negative current when a voltage source supplies current to the circuit.

<details>
<summary>Pin order, references and model accuracy</summary>

The <code>EF86_DIEGO</code> subcircuit uses the node order <strong>A, G2, G1, K</strong>. The suppressor grid (G3) is tied internally to the cathode. The model assumes a fully warmed-up tube. Positive control grid current follows [Ayumi Nakabayashi’s approximation for the 6267](https://ayumi.cava.jp/audio/index.html).

On data points held out of the fit, the RMS error was 0.105 mA for plate current on Philips curve B and 0.082 mA for screen current on Tesla page 11. Those figures describe the respective data sets. The accuracy of the low-voltage example above remains an open question.

</details>
