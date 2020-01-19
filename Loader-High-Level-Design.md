# Overall Function

To load data points from a source (File, String, Device) and pre-process these ready for enrichment.

## Supported Inputs

* String
* File (GSD, GPX)

## Supported Targets

* Direct (in-process call to Enrich function)
* File (JSON format)
* AWS SQS

## Stages

Loader covers the first sequential stage of loading.

### Load

Load and parse data from the source.

### Clean

Clean removes any outlying values. Also calculates some basic 1-point (Cartesian coordinates) and 2-point values (distance, altitude delta, speed delta).

### Interpolate

Fills gaps in data using an interpolation function.

### Output

Writes batch of data to next phase.