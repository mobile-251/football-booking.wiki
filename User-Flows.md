# User Flows

## Flow 1: Book a football pitch
```mermaid
flowchart TD
  A[Open the app] --> B[Search for pitches]
  B --> C{Is the desired slot available?}
  C -->|Yes| D[Select pitch, time, and price]
  D --> E[Invite team and review booking]
  E --> F[Confirm and pay]
  F --> G[Receive booking confirmation]
  C -->|No| H[Adjust filters or pick another date]
  H --> B
```

## Flow 2: Venue manages an incoming booking
```mermaid
flowchart TD
  A[Venue receives notification] --> B[Review booking details]
  B --> C{Changes required?}
  C -->|No| D[Accept booking]
  D --> E[Availability calendar updates]
  C -->|Yes| F[Propose alternate slot]
  F --> G[Notify team]
  G --> H{Team accepts change?}
  H -->|Yes| D
  H -->|No| I[Decline and trigger refund]
```

> Add supporting diagrams in `diagrams/flow-booking.png` or similar when available.
