# Flood-exceedance-file
Reads rail line + station KMLs, snaps stations to the line, builds segments between consecutive stations, densifies each segment into points, samples flood-depth TIFF rasters for multiple return periods, takes max depth per segment, computes exceed/non-exceed probabilities, fits a Weibull CDF, saves plots and a per-segment JSON summary.
