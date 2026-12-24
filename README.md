# OFET Readout Circuit Simulation (LTspice)

A simulation of how a threshold-voltage shift in a p-type, organic-transistor-like sensor
changes its drain current, and how a transimpedance amplifier (TIA) with a low-pass filter
converts that small current change into a measurable voltage.

## Circuit
- p-type transistor modelled with a Level-1 PMOS model using OFET-like parameters
  (KP = 1.15e-9, W/L = 1000 µm / 50 µm, Vth = -2 V)
- Source at 20 V, gate at 10 V
- Ideal amplifier (gain 1e6) with Rf = 1 MΩ and Cf = 1 nF (time constant 1 ms)

**Schematic**

![Schematic](ofet_schematic_asc_file.png)

## Results

**1. Effect of the threshold voltage (DC operating point)**

| Threshold voltage (V) | V(out) |
|---|---|
| 2.0 | -0.883 V |
| 2.6 | about -0.756 V |

A 0.6 V threshold shift changes the output by about 127 mV.

![V(out) against threshold voltage (x-axis: vt in volts)](vt_sweep.png)

**2. Transient response to a sensing event**

A 0.5 V step in the gate voltage at 5 ms (imitating a sensing-induced threshold shift)
moves the output from about -883 mV to about -776 mV, settling within a few milliseconds.

![Transient response from the netlist](transient.png)

![Transient response from the schematic](schematic_output.png)

## Files
- `OFET_readout_schematic.asc`: LTspice schematic (transient analysis)
- `ofet_readout.cir`: netlist, DC operating point for different threshold voltages
- `ofet_readout_transient.cir`: netlist, transient response to a gate-voltage step

## How to run
Open the `.asc` or a `.cir` file in LTspice and press Run.

## Limitations
- Simplified Level-1 MOSFET model with typical (not fitted) parameters
- Ideal amplifier and no noise
- No measured data and no bending effects

## Next steps
Calibrate the model with measured transfer curves, use a real op-amp,
add noise, and extend to a multi-channel readout.
