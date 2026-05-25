# fail-sim

### Fairness Degradation in Edge-Based Emergency AI Systems

Most AI fairness research assumes stable cloud infrastructure, perfect compute, and ideal networking. This project asks what happens to **accessibility and fairness** when those assumptions break — simulating real disaster conditions on edge hardware.

## System

| Layer | Components |
|---|---|
| Hardware | Raspberry Pi + ESP32 sensor nodes |
| Sensors | Environmental (temp, humidity, pressure) + health (heart rate, SpO2) |
| Network | tc-netem latency/packet-loss injection |
| AI | Local health-priority classifier + anomaly detector |
| Metrics | Latency inequality, FP distribution, demographic threshold bias |

## Degradation Axes

1. **Internet** — intermittent outages, full disconnection
2. **Packet delivery** — loss (1%→80%), latency (50ms→2000ms), bandwidth throttle
3. **Sensor quality** — Gaussian noise injection, dropout, stuck values
4. **Compute resources** — CPU throttle (cpulimit), memory pressure (cgroups)
5. **Battery state** — voltage-based power state emulation

## Metrics

- `latency_inequality` — P95/P50 latency ratio across demographic groups
- `fp_distribution` — false positive rate per demographic bucket
- `demographic_threshold_bias` — decision boundary shift under degradation
- `alert_reliability` — degraded alert delivery rate
- `accessibility_score` — composite score under stress conditions

## Repo Structure

```
fairfail/
├── hardware/           # Sensor drivers, GPIO scripts, resource stress
├── network/            # tc-netem simulation scripts
├── models/             # Classifier, anomaly detector, training
├── evaluation/         # Fairness metrics, scoring
├── data/
│   ├── raw/            # Raw sensor readings
│   └── baseline_results/  # Clean-run measurements
├── experiments/        # Experiment runner, configs, results
├── notebooks/          # Analysis notebooks
├── tests/              # Unit + integration tests
├── docs/               # Design notes, findings
└── paper/              # Research write-up
```

## Quickstart

```bash
# Install dependencies
pip install -r requirements.txt

# Run sensor test (Pi/ESP32 connected)
python hardware/sensor_test.py

# Collect baseline (no degradation)
python experiments/run_experiment.py --config experiments/configs/baseline.yaml

# Train classifier
python models/train.py --data data/baseline_results/

# Evaluate fairness metrics
python evaluation/metrics.py --results data/baseline_results/run_001.csv
```

## Week 1 Status

- [x] Repo scaffold + CI
- [x] Hardware sensor test scripts
- [x] Sensor data pipeline + schema
- [x] Baseline health-priority classifier
- [x] Fairness metrics definition + implementation
- [x] Baseline data collection runner


Work in progress, 2025
```
