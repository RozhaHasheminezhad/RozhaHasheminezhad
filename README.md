![Rozha Hasheminezhad — Satellite communications and signal processing](./assets/orbit.svg)

I’m **Rozha Hasheminezhad**, an M.Sc. student in Telecommunication Systems at Iran University of Science and Technology (IUST). I study **distributed beamforming in low Earth orbit (LEO) satellite networks**.

I’m looking for **PhD opportunities and research collaborations** in satellite communications, signal processing and 6G non-terrestrial networks (NTN).

[Connect on LinkedIn](https://www.linkedin.com/in/rozha-hasheminezhad/) · [Explore my repositories](https://github.com/Rozhaha?tab=repositories)

## Research

**How can satellites serve multiple users while limiting interference when each satellite knows only part of the radio channel?**

Sharing observations can improve a satellite’s channel estimate, but the channel may change while the satellite waits. I use statistical signal processing, channel estimation and optimization to study when sharing information helps satellites coordinate their beams.

## Selected work

### [How long should an OFDM cyclic prefix be?](https://github.com/Rozhaha/ofdm-cyclic-prefix)

I simulated a 64-subcarrier QPSK link in Python and NumPy. Three copies of the signal reach the receiver with delays of 0, 2 and 5 samples. Extending the prefix by one sample covers the last echo.

| Cyclic prefix | RMS symbol error |
| --- | ---: |
| 4 samples | 0.0485 |
| 5 samples | 2.7 × 10⁻¹⁶ |

With a five-sample prefix, the receiver discards the overlap from the previous symbol. In this noise-free simulation with perfect timing and a known channel, only rounding error remains.

[Read the Python code](https://github.com/Rozhaha/ofdm-cyclic-prefix/blob/main/experiment.py) &nbsp; · &nbsp; [View the plot](https://github.com/Rozhaha/ofdm-cyclic-prefix/blob/main/prefix.png) &nbsp; · &nbsp; [Reproduce the results](https://github.com/Rozhaha/ofdm-cyclic-prefix#reproduce)

### GPS/INS navigation during a GPS outage

For my B.Sc. thesis in Electronic Engineering at IUST, I combined a Kalman filter with an LSTM neural network in MATLAB to estimate navigation errors when GPS was unavailable.

After a simulated 100-second outage, the revised model’s horizontal error was **44 m**, down from **195 m** in the earlier version. The Kalman filter alone also achieved 44 m.

## Teaching

As a teaching assistant for **Communication Systems I**, I lead problem-solving sessions on sampling, Fourier analysis and analog modulation. I’ve also taught electric circuits, electronics and undergraduate labs.

**Tools** · Python, NumPy, MATLAB, PyTorch, VHDL and Linux
