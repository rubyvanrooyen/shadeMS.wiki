# Data inspection
**Aim**: Inspecting data quality and quick visualisation.

The initial step to a typical radio imaging workflow is that some level of standard flagging is applied at the start of data processing.
Followed by various data views to find and identify time and frequency dependent features due to the atmosphere, RFI or instrument issues.
Generally by averaging over the widest bandwith (wideband) spectral window in the observation file.

**Assumption**: Standard CASA measurement set with no or basic flagging applied


### Bandpass inspection: amplitude over frequency


### Time series inspection: amplitude over time


Looking at the passband is essential for L-band data.
Basically only 40% of the MeerKAT L-band sub-band is really clean.
If a satellite passes close to the target, the signal will saturate.
The non-linearity of the saturated signal will change the passband and cause harmonic spikes in the passband.
Average over channel to create a time series over the observation to identify timestamps to remove

(may be useful for higher frequencies as 5G and other telecoms encroach -- atmospheric issues as clouds pass by -- also for UHF since we are sensitive to the ionosphere and solar cycles.)


