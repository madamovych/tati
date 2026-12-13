# TATI — Threshold-Aware Trend Indicator

TATI is a compact graphical notation for representing the current and developing state of numerical parameters in real-time monitoring systems.

## Motivation

Inspired by financial data visualization, TATI adds threshold-aware trend information to technological diagrams without significantly increasing their visual complexity. It complements historical trend charts rather than replacing them.

![Current and developing state](images/concept.png)

## Indicator Semantics

The current status is supplied by the monitoring system. The developing severity is evaluated independently from the measurement and its direction of movement.

![Indicator semantics](images/semantics.png)

## Graphical Notation

![Graphical notation](images/notation.png)

## Deterioration and Recovery

![Deterioration and recovery](images/state-transitions.png)

### Developing Severity

Each bounded operating region is divided by its midpoint. Movement towards the midpoint retains the region's severity; movement away from it, or starting at it, indicates the severity of the adjacent region in the direction of movement.

In an unbounded region, movement towards its finite boundary indicates the adjacent region's severity; movement away retains the current region's severity. Missing or empty regions are skipped. Without configured limits, developing severity is normal.

TATI does not extrapolate or predict future values.

## Trend Evaluation and Stabilization

![Trend stabilization](images/trend-stabilization.png)

```text
EvaluateTrend(previousValue, value, delta):
    difference = value - previousValue
    if difference == 0:
        return 0
    if delta > 0 and abs(difference) >= delta:
        return 2 * sign(difference)
    return sign(difference)

StabilizeTrend(previousTrend, trend):
    if previousTrend * trend > 0:
        return trend
    return 0
```

The first measurement has no trend. Retain the previous raw trend, not the displayed trend. The magnitude threshold `delta` is expressed in units per update; zero disables rapid-change classification.

## Geometry

![Geometry specification](images/geometry.png)

Reusable SVG templates: [High](tati-high.svg) and [Low](tati-low.svg). Line and triangle visibility, orientation and color can be controlled independently.

## Complete Notation Reference

![Complete notation reference](images/reference.png)

Example limits: L3 = 15, L2 = 18, L1 = 20, H1 = 24, H2 = 26, H3 = 30.

## Related Work

- *The High Performance HMI Handbook* (2008).
- [Graphical process variable trend monitoring — WO2014145495A2](https://patents.google.com/patent/WO2014145495A2/en).
- [Displays for a medical device — US20130338465A1](https://patents.google.com/patent/US20130338465A1/en).

The original illustrations are available as an editable [OpenDocument presentation](tati.odp)