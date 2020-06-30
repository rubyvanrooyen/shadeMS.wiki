Visualising data over time and frequency before, during and after calibration

## Amplitude over channel (frequency)
```
plotms(vis=msfile, xaxis='freq', yaxis='amp', field='0', antenna='*&&&', coloraxis='corr', plotrange=[0.850, 1.712, 0, 0])

shadems msfiles/medium.ms --xaxis FREQ --yaxis DATA:amp --field 0 --corr XX,YY --xmin 0.85e9 --xmax 1.712e9
```

| PlotMS | shadeMS |
| :---   |    ---: |
|xaxis='freq', | --xaxis FREQ


