# Anomaly Detection xApp for O-RAN Near-RT RIC

## What this is
An ML-based xApp deployed on the O-RAN Software Community 
Near-RT RIC platform that detects anomalous User Equipment (UE) 
behaviour in real time and triggers traffic steering handovers.

## What it does
- Connects to InfluxDB and reads live UE metrics every 0.5 seconds
  (throughput, RSRP, RSRQ, RSSINR, PRB usage)
- Runs an Isolation Forest model to classify UEs as normal or anomalous
- Identifies degradation type using a rule-based CAUSE classifier
- Sends anomalous UE data (UE-ID, DU-ID, degradation type) to the 
  Traffic Steering xApp via RMR messaging
- Collaborates with QoE Predictor xApp to trigger cell handovers
- Stores results back to InfluxDB for visualisation

## Architecture
Near-RT RIC (O-RAN SC F-release) → AD xApp → TS xApp → QP xApp → E2 interface → RAN

## Tech stack
Python, Isolation Forest (scikit-learn), Docker, Kubernetes, 
Helm, InfluxDB, RMR messaging, O-RAN SC ric-dep, VMware

## Results
- 15% improvement in network reliability metric
- Real-time detection loop: 10ms–1s control cycle
- Tested on pre-recorded live O-RAN network dataset with 
  Isolation Forest + DBSCAN benchmark comparison

## Deployment
Built on O-RAN SC F-release using ric-dep Helm charts.
Kubernetes v1.16+, Helm v2.12+, Docker v20.10+, Ubuntu 20.04

## Thesis
Full thesis available on request.
