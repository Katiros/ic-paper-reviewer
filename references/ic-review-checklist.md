# IC Paper Review Checklist

Use this checklist when reviewing integrated circuit papers in depth.

## Common Evidence Levels

- **Measured silicon**: strongest for implementation claims, but still check sample count, test setup, calibration, package/PCB effects, and omitted blocks.
- **Post-layout simulation**: useful before tapeout; needs extracted parasitics, corners, Monte Carlo, realistic models, and testbench credibility.
- **Schematic simulation**: weak for layout-sensitive claims such as noise, matching, timing closure, RF performance, stability, and high-current power paths.
- **Analytical model only**: useful for intuition; insufficient for final performance claims unless validated.

## Domain-Specific Review Points

### Analog and Mixed-Signal

Check noise budget, offset/mismatch, linearity, stability margins, input/output swing, common-mode range, PSRR/CMRR, reference dependence, clocking, calibration overhead, and whether ADC/DAC FoMs include all relevant power and area.

### RF, mmWave, and Wireline

Check de-embedding, calibration, impedance environment, test fixture loss, phase noise integration bandwidth, EVM/BER conditions, blocker tests, linearity metrics, LO distribution, packaging, antenna or pad effects, and whether bandwidth/range claims are measured across process and temperature.

### Digital, Compute, and Memory

Check process/voltage/frequency normalization, workload representativeness, SRAM/compiler assumptions, memory hierarchy, IO exclusion, place-and-route realism, timing closure, IR drop, thermal limits, data movement cost, precision/accuracy trade-offs, and comparison to strong baselines.

### Power Management

Check load transient setup, efficiency across load range, inductor/capacitor assumptions, quiescent current, startup, stability, ripple, protection features, passives area/volume, thermal behavior, and whether external components are counted fairly.

### Sensors and Biomedical Interfaces

Check sensor model realism, electrode/interface assumptions, input-referred noise, motion artifacts, safety constraints, calibration, drift, common-mode interference, and whether demonstrations use realistic signals.

### EDA and Design Automation

Check benchmark diversity, reproducibility, runtime, constraints, foundry-rule realism, comparison to production tools or strong academic baselines, ablations, failure cases, and whether generated layouts/circuits are silicon-credible.

## Innovation Categories

- **Architecture-level**: new partitioning, signal path, system integration, or scaling strategy.
- **Circuit-level**: new topology, biasing, compensation, switching scheme, calibration loop, or device use.
- **Method-level**: new design/optimization/verification/measurement method.
- **Implementation-level**: unusually compact, low-power, high-yield, robust, or highly integrated realization.
- **Application-level**: enables a new operating regime or product-relevant capability.

## Red Flags

- Compares measured silicon against simulated prior work without caveat.
- Reports only peak efficiency, peak SNDR, best-case phase noise, or one temperature/process point.
- Excludes buffers, references, clock generators, calibration engines, memories, passives, pads, or off-chip support that competitors include.
- Uses a custom FoM or normalization that hides a key trade-off.
- Claims generality from one narrow benchmark or operating point.
- Lacks layout, area, test setup, or reproducibility details for a claimed implementation result.
- Conclusion repeats target specifications rather than demonstrated evidence.

## Reliability Labels

- **Strongly supported**: measured or rigorously validated evidence covers the claimed operating range and fair comparisons.
- **Partially supported**: main idea works, but important ranges, baselines, or blocks are missing.
- **Weakly supported**: claims rely mostly on limited simulation, single-point data, or selective comparison.
- **Unsupported**: evidence does not demonstrate the stated conclusion or contradicts it.

## Engineering Lesson Extraction

Look for reusable items:

- trade-off curves and design equations;
- topology choices and why they work;
- calibration or background correction schemes;
- layout, matching, isolation, and clocking practices;
- measurement setup tricks and pitfalls;
- verification coverage that would reduce tapeout risk;
- constraints that matter when moving from paper result to product design.
