# PixelSet

## About dataset

- Satelite image time series made by [Sentinel-2](https://sentiwiki.copernicus.eu/web/s2-mission)

- Unzipped size 75GB

- Data stored parcel.npy - numpy arrays

- Parcel shape [`Imaging frequency`x`Band`x`Pixels`]

- Pixels count varries from tens to tens of thousands

- No spatial coordinates given for pixels

- ![Features histogram](/figures/features_hist.png)

## Preprocessing

- Too many pixels

- Remove pixels at random, capped at 100 TODO(for now)

- Random deletion should preserve distribution

- ![Bands distribution](/figures/zmeny.png)
