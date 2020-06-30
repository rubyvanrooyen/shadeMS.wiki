Visualising data over time and frequency before, during and after calibration



## Amplitude over frequency (channel)
From within the CASA interface display uncalibrated amplitude of auto-correlation baselines over the bandpass frequency.
```
plotms(vis=msfile, xaxis='freq', yaxis='amp', field='0', antenna='*&&&', coloraxis='corr', plotrange=[0.850, 1.712, 0, 0])
```


```
shadems msfiles/medium.ms --xaxis FREQ,CHAN --yaxis DATA:amp:XX,DATA:amp:YY --field 0 --corr XX,YY --colour-by DATA:amp:XX,DATA:amp:YY --xmin 0.85e9 --xmax 1.712e9

$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --colour-by DATA:amp --xmin 0.85e9 --xmax 1.712e9 --png testing.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --xmin 0.85e9 --xmax 1.712e9 --png testing.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --colour-by DATA:amp --xmin 0.85e9 --xmax 1.712e9 --png testing.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --colour-by DATA:amp:XX --xmin 0.85e9 --xmax 1.712e9 --png testing.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --colour-by DATA:amp:XX --xmin 0.85e9 --xmax 1.712e9 --png testingXX.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --colour-by DATA:amp:YY --xmin 0.85e9 --xmax 1.712e9 --png testingYY.png
$ shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --xmin 0.85e9 --xmax 1.712e9 --png testing.png

```
**Note the difference**:
* Default behaviour in CASA `plotms` is frequencies in GHz, while `shamems` has frequencies in Hz



## Command mapping table

| plotms | shadems |
| :---   | :---    |
|xaxis=['freq','chan'] | --xaxis [FREQ,CHAN] |
|yaxis='amp' | --yaxis DATA:amp |
|field='0' | --field 0 |
|antenna='*&&&' | --corr XX,YY |
