## Introduction

With the constantly increasing amount of data that needs to be handled in computational mass spectrometry we start to reach the boundary of what is possible given the current design and implementation of the OpenMS kernel. 
Already in 2012 the OpenMS core team discussed and identified the need for a redesign of the OpenMS kernel with respect to it's scalability and ease of use.
So far, only partial solutions have been proposed that lack the approval of the OpenMS core team as well as the OpenMS community.

This document summarises the discussion of the OpenMS core team, held at the OpenMS developer retreat in Izmir, Turkey 2014.

## Detailed problem description

With modern mass spectrometry instruments and measurement techniques the amounts of data that need to be analysed in computational mass spectrometry reach magnitudes that do not fit into the main memory of neither desktop nor clusters machines. 
Therefore the OpenMS kernel has to be redesigned to decouple the algorithms from the actual implementation of the data structures.

Here we describe the interfaces and concepts we plan to implement for OpenMS 2.0. 
The OpenMS team has acknowledged the fact, that this will only be possible in an incremental way, i.e., implementing those interfaces on top of the existing data structures and then switch the individual classes to the new design, instead of a large redesign in a  separate development line.

## Benchmarking the changes

Before we start to implement individual changes we intend to create a benchmark suite. 
This benchmark suite should enable us to assess the changes in memory consumption and runtime due to the new data structures. 

TODO: some more on benchmarks (Chris?)

## Spectrum interface

The first decision reached during the discussion was to abandon the Peak data structure. 
It will be replaced by a tuple of `double`s such that a spectrum is a combination of two `std::vector<double>` 

```cpp
class ISpectrum
{
  std::vector<double> intensities;
  std::vector<double> positions;
}
```

with invariant `intensities.size() == positions.size()`.
