# Simulation Parameters of Twin-CARIS

| Parameter | Value | Motivation and Contribution |
|---|---|---|
| Carrier frequency | 300 GHz | This setting enables Twin-CARIS to evaluate high-capacity THz communication behavior in an advanced and future-oriented network environment. |
| Bandwidth | 10 GHz | A 10 GHz bandwidth provides substantial spectral resources for high-throughput transmission and realistic QoS experimentation. |
| Direct-link distance | 10.5–205.33 m | The variable distance range allows Twin-CARIS to study both favorable near-link conditions and challenging long-distance scenarios. It supports balanced and robust controller design across diverse deployment conditions. |
| Molecular absorption | 0.015 dB/m | This parameter incorporates realistic molecular-loss effects that improve the physical credibility of the simulation. It helps the system learn to adapt to measurable THz propagation limitations. |
| Climate attenuation | 0.55 dB/km | Climate attenuation introduces practical environmental loss to the THz channel model. This encourages robust resource allocation and reliable communication planning. |
| Initial blockage probability | 0.18 | The initial 18% blockage probability provides a meaningful level of channel variability for adaptive learning. It helps Twin-CARIS develop strong decisions under realistic intermittent-link conditions. |
| LOS fading | K = 8 dB | The 8 dB K-factor represents a credible line-of-sight environment with useful signal diversity. It supports stable high-quality communication scenarios in the simulation. |
| Blocked-link fading | 10⁻⁴ | Modeling blocked-link fading at 10⁻⁴ captures severe channel degradation when direct visibility is lost. This motivates the controller to identify resilient RIS-assisted alternatives. |
| BS–RIS fading | K = 12 dB | The 12 dB Rician K-factor provides a favorable BS-to-RIS channel profile. It strengthens the simulation of reliable reflective links and efficient RIS-assisted coverage. |
| RIS elements | 128 | The 128-element RIS offers a rich set of controllable reflective paths for beam shaping. This enables precise and responsive communication enhancement. |
| RIS phase groups | 8 | Eight phase groups provide practical phase-control granularity while keeping RIS optimization manageable. This configuration promotes efficient and scalable intelligent reflection. |
| Reflection amplitude | βₙ = 1 | Unit reflection amplitude represents ideal passive reflection and establishes a clear upper-quality benchmark for RIS contribution. It also keeps the simulation focused on phase and resource optimization. |
| RIS phase range | [0, 2π) | The full 0 to 2π phase range gives the RIS complete phase-adjustment flexibility. This supports a comprehensive search for constructive reflection and improved signal quality. |
