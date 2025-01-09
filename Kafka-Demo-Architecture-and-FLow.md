## Kafka Architecture:

[Producer Service] ──────────────────► [Kafka Broker] ◄──────────────────── [Consumer Service]
     │                                      │                                      │
     │                                      │                                      │
     ▼                                      ▼                                      ▼
[Performance Metrics] ────────────────► [SEQ Logging] ◄─────────────────── [Performance Metrics]
     │                                      │                                      │
     │                                      │                                      │
     └──────────────────────────► [Monitoring Dashboard] ◄─────────────────────────┘

## Producer Flow:
Message Creation ──► Serialization ──► Kafka Topic ──► Delivery Confirmation ──► SEQ Logs

Consumer Flow:
Topic Subscription ──► Message Reception ──► Deserialization ──► Processing ──► SEQ Logs

## Metrics Flow:
Performance Data ──► SEQ Collection ──► Dashboard Display
    │
    ├─► Message Counts
    ├─► Processing Times
    ├─► Throughput Rates
    └─► Error Tracking

## Network Structure:
┌─────────────────────────── kafka-net Network ───────────────────────────┐
│                                                                         │
│  ┌─────────────┐        ┌──────────┐         ┌────────────┐             │
│  │    Kafka    │◄─────► │ Producer │◄─────── │  Consumer  │             │
│  └─────────────┘        └──────────┘         └────────────┘             │
│         ▲                     ▲                    ▲                    │
│         │                     │                    │                    │
│         └─────────────────────┴────────► SEQ ◄────                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


