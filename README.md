# Battery Degradation - SOH

The full dataset has 3 batches. I used Batch 1 only on purpose: before predicting anything, I wanted to understand how one batch actually degrades.<br>
SOH (State of Health) = current capacity / initial capacity. I tracked capacity vs cycle for cell b1c0 (Batch 1, cell 0), and compared its dQ/dV curve at cycle 10 vs cycle 500 to see how the peaks shift and shrink as the cell ages.

## Data
Severson et al., 2019 - Batch 1 only, LFP / graphite cells.
MIT / Stanford / Toyota Research Institute.

Download the Severson dataset and place this file in `data/`:
`2017-05-12_batchdata_updated_struct_errorcorrect.mat`

I used Batch 1 only on purpose. Before predicting anything, I wanted to understand how one batch actually degrades.

## Exploring the MIT file first

The MIT file is not a CSV. It is an HDF5 file, opened with `h5py`.

```python
<class 'h5py._hl.group.Group'>
['Vdlin', 'barcode', 'channel_id', 'cycle_life', 'cycles', 'policy', 'policy_readable', 'summary']
Total keys: 8
```

Cell 0:<br>
• cycle_life: [[1190.]]<br>
• summary keys: ['IR', 'QCharge', 'QDischarge', 'Tavg', 'Tmax', 'Tmin', 'chargetime', 'cycle']<br>
• cycles keys: ['I', 'Qc', 'Qd', 'Qdlin', 'T', 'Tdlin', 'V', 'discharge_dQdV', 't']<br>
• QDischarge shape: (1, 1189)<br>
• First 5 QDischarge: [0. 1.0706892 1.0719005 1.0725095 1.073174]<br>
summary is one value per cycle. cycles is the full time series inside each cycle.
I used summary/QDischarge for SOH vs cycle, and cycles/discharge_dQdV for dQ/dV vs voltage.

## What I did
Took one cell, b1c0 (Batch 1, cell 0), and followed it from cycle 0 to 1200.<br>

Capacity (Ah) vs cycle: SOH = Q / Q_nominal * 100. Marked 80% as end of life.<br>
From cycle 0 to 1200, capacity decreases linearly. There is no knee-point.<br>

dQ/dV vs Voltage (V), cycle 10 vs cycle 500:<br>
Cycle 10 is fresh, cycle 500 is aged.<br>
At the peak around 2.37 V, the dQ/dV curve clearly shrinks.<br>
That shrinkage is lithium inventory loss.<br>

That's it. Two plots, but they tell the whole story.

## Result

Capacity fade looks linear and stable, with no knee-point.<br>
dQ/dV tells a different story: by cycle 500, the peak at 2.37 V has shrunk, showing degradation that the SOH curve alone does not explain.

## Files

| File | What it does |
| --- | --- | 
| battery-degradation-soh.ipynb | Capacity vs cycle for b1c0, dQ/dV 10 vs 500 |
| dQdV_full.png | dQ/dV full curve, cycle 10 vs 100 |
| dQdV_zoom_peak.png | dQ/dV peak zoom, cycle 10 vs 500 |
| soh_vs_cycle.png | Capacity / SOH vs cycle |
| requirements.txt | pandas, numpy, matplotlib, h5py, jupyter |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook battery-degradation-soh.ipynb
```





