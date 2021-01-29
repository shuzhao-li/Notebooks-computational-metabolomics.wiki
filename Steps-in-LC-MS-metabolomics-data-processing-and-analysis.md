There are many software projects in computational metabolomics. Many have complex structures and some are excellent.
As often in science, it is from difficult to impossible for a single project or single group to meet the ever evolving demand of technologies.

Here, we try to outline the major steps in mass spectrometry based metabolomics data processing and analysis, intended functions and goals.

Detailed discussion on tools and technical considerations is at our repository on containers:

https://github.com/shuzhao-li/docker-metabolomics/wiki


## Preprocessing

### Conversion of raw data to open formats

- Manufacturers' tools
- MSconvert
- ThermoRawFileParser (https://github.com/compomics/ThermoRawFileParser)

Conversion from Profile to Centroid data can be done by the above tools, or other tools e.g. MSnbase.

### Chromatographic peak detection 

In LC-MS data, peaks are 3-D. People often refer "peak picking" to finding peaks in the m/z axis. When centroiding is performed on the data, it is collapsing each m/z peak into a single representative value, thus equivalent to "peak picking". 

When working with centroid data, the peak detection will be mainly on the axis of retention time, i.e. chromatograms.


### Alignment and correspondence

In high-res data, alignment of m/z is straight forward. Retention time alignment is usually critical.

Alignment across samples (correspondence) is where most problems occur.

## Annotation 

- grouping ions
- computational annotation
- identification, including matching to libraries of authentic compounds, and MS/MS.

## Quality control

Both before and after pre-proccessing


## Batch correction, normalization


## Statistical analysis

Follow good practice in statistics.
Check data distribution.
If the data contain many missing values, choose statistical approach accordingly.

## MWAS

## Pathway analysis

## Integration with other data types

## LC-MS/MS

To add.
