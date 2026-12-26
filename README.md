![Rozha Hasheminezhad — Satellite communications and signal processing](./assets/orbit.svg)

**M.Sc. student in Telecommunication Systems** · Iran University of Science and Technology  
[LinkedIn](https://www.linkedin.com/in/rozha-hasheminezhad/) &nbsp; · &nbsp; [Public repositories](https://github.com/Rozhaha?tab=repositories)

## Research

**How much information do satellites need to share to suppress interference together?**

I study distributed beamforming in low Earth orbit (LEO) networks. I’m interested in when a receiver should use a fresh local channel estimate and when it should wait for observations from neighboring satellites.

## Featured experiment

### [How long should an OFDM cyclic prefix be?](https://github.com/Rozhaha/ofdm-cyclic-prefix)

In a simulated channel with three paths, the last echo arrives five samples late. Extending the prefix by just one sample changes how well the receiver recovers the transmitted symbols.

| Cyclic prefix | RMS symbol error |
| --- | ---: |
| 4 samples | 0.0485 |
| 5 samples | 2.7 × 10⁻¹⁶ |

The five-sample prefix covers the channel memory. With perfect timing, a known channel and no noise, only numerical rounding error remains.

[Read the Python code](https://github.com/Rozhaha/ofdm-cyclic-prefix/blob/main/experiment.py) &nbsp; · &nbsp; [View the plot](https://github.com/Rozhaha/ofdm-cyclic-prefix/blob/main/prefix.png) &nbsp; · &nbsp; [Run the experiment](https://github.com/Rozhaha/ofdm-cyclic-prefix#reproduce)

## More of my work

**GPS/INS navigation** · For my undergraduate thesis, I combined Kalman filtering with an LSTM network in MATLAB. At the end of a simulated 100-second GPS outage, the revised model reduced horizontal error from 195 m to 44 m, matching the Kalman filter alone.

**Teaching** · I lead problem-solving sessions for Communication Systems I on sampling, Fourier analysis and analog modulation.

**Tools** · Python, NumPy, MATLAB, PyTorch, VHDL and Linux
