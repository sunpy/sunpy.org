---
blogpost: true
date: Dec 4 2026
author: Laura Hayes, others
category: Update
tags: sunpy, ndcube, map
---

# The What, Why, and How of moving SunPy Map to NDCube

`Map` is one of the most important parts of the `sunpy` core package.
It holds an array representing an observation of the Sun in two spatial dimensions together with its metadata.
These metadata include, but are not limited to, the date the observation was made, which instrument made the observation, and where the instrument was pointing.
From this metadata, `Map` builds a World Coordinate System (WCS), which links each pixel in the image to a position on the sky.
The WCS is what lets you plot, crop, rotate and reproject images from many different instruments, all in the same way.

Until now, `Map` was built directly on [`NDData`](https://docs.astropy.org/en/stable/nddata/), a general data container from `astropy`.
`NDData` can keep an image together with its units, mask and uncertainty, but it does not provide the tools needed to work with solar coordinates, so `Map` had to add its own.

At the same time, the SunPy project was also developing [`ndcube`](https://docs.sunpy.org/projects/ndcube/), a package for data with any number of dimensions and a WCS that describes them.
For example, this could be a series of images in time, or a spectrum at every point in an image, where the WCS also describes an additional time or wavelength axis, respectively.
The [first version of `ndcube`](../2018/2018-02-25-ndcube.rst) was released in 2018 for data with a FITS WCS.
A [major redesign](../2021/2021-10-29_sunpy_31_ndcube_20.rst) followed in 2021, which moved it to the shared [Python interface for WCS](https://zenodo.org/record/1188875) (known as APE 14), so that it could work with other types of WCS too.
Packages such as `dkist`, `irispy-lmsal`, `sunraster` and Astropy's `specutils` now use it.

In `sunpy` 8.1, we have brought the two together: `Map` is now built on `NDCube`.
This gives `Map` some new features, and means that future improvements to these shared tools can benefit both maps and cubes.
This is a big change to how `Map` works inside, but we have tried to keep the effect on users small.
Maps are still created and plotted in the same way, and most code should keep working.
However, some things have changed.
In this blog post we want to explain what we have done, why we have done it, and what it means for you.

## What has changed?

Inside `sunpy`, the `Map` class used to be built directly on `NDData`.
Now `Map` is built on `NDCube`, which is itself built on `NDData`.

`NDCube` now looks after the general jobs, such as slicing, cropping, arithmetic and reprojecting.
`Map` adds detailed handling of the metadata from many different instruments, such as the position of the observer and the solar radius.
It also adds solar-specific functionality for two-dimensional images, such as drawing the solar limb or a coordinate grid on a plot.

## Why did we do this?

We had two versions of many of the same things, such as reprojecting and arithmetic.
Now we can maintain this code in one place and all users benefit.

Maps and cubes also now share many of the same methods.
For example, `crop` works on both.
This means that functions which accept an NDCube object should now also accept a Map.

`Map` also gets tools that `NDCube` already had, without us having to write them again.
For example, you can now slice a map, just like a NumPy array:

```python
import sunpy.map
from sunpy.data.sample import AIA_171_IMAGE

aia = sunpy.map.Map(AIA_171_IMAGE)
cutout = aia[260:460, 680:880]  # rows, then columns
```

The new map knows where it is on the Sun, so it still plots correctly.
As with a NumPy array, the slice shares its data with the original map, so changing one changes the other.
Use Python's `copy.deepcopy(cutout)` if you want an independent map.

You can crop a map around any number of points, which gives you the smallest rectangle of pixels that contains all of them:

```python
import astropy.units as u
from astropy.coordinates import SkyCoord

points = SkyCoord([-600, -100, 150] * u.arcsec, [-500, 200, -250] * u.arcsec, frame=aia.coordinate_frame)
cropped = aia.crop(*points)
```

This is a little different from `submap`, which is still there too.
`submap` takes two points as the opposite corners of a rectangle on the sky, and makes sure that the whole rectangle is included, while `crop` only looks at the points you give it.
With the same two points they give the same result on most maps, but they can differ if the map is rotated.
`crop` also shares its data with the original map, like a slice, while `submap` makes a copy by default.
The documentation has [a guide to when to use each one](https://docs.sunpy.org/en/stable/topic_guide/data/submap_vs_crop.html).

You can convert the units of the data:

```python
from sunpy.data.sample import HMI_LOS_IMAGE

hmi = sunpy.map.Map(HMI_LOS_IMAGE)
hmi_tesla = hmi.to(u.T)  # gauss to tesla
```

And you can set the WCS of a map, and its metadata is updated to match:

```python
new_wcs = aia.wcs.deepcopy()
new_wcs.wcs.crpix = [10, 20]
aia_shifted = sunpy.map.Map(AIA_171_IMAGE)
aia_shifted.wcs = new_wcs
```

There is also a new `rebin` method, which makes a map smaller by averaging blocks of pixels.

More methods and operations on Map now propagate the masks and uncertainties.
The documentation has [a table of what each one does](https://docs.sunpy.org/en/stable/reference/map.html#map-operations).

## What does this mean for me?

If you use `sunpy` for your science, you get new tools, and most of your code should keep working.
Many of the changes only give a warning, so you can update your code when you have time, but a few can change your results without one.
We suggest reading the list below, especially the part about `map.wcs`.

If you work with multi-dimensional data, maps and cubes now have more in common, so what you know about one will often help you with the other.

If you use `Map`, please test your code with 8.1 and let us know how it goes!
The more feedback we get the better we can make Map and NDCube for everyone.

Just note that we'll continue to support 8.0 with bugfixes and dependency updates for at least the next 6 months, and longer if needed.
If you don't want to upgrade yet, but run into a bug on 8.0 please let us know!

## What might break?

We've worked hard to keep this list short, and most of the changes have a simple fix.

### These can change your results without an error

The most important one is that `map.wcs` now keeps the units of the map's metadata, usually arcseconds, instead of converting to degrees.
If you use raw numbers from the WCS, check your code:

```python
aia.wcs.wcs.cdelt[0]  # 8.0: 0.000667 (degrees), 8.1: 2.40 (arcseconds)
aia.scale[0]  # 2.40 arcsec / pix in both
```

This also affects `pixel_to_world_values` and plotting with `ax.get_transform("world")`.
Code that uses `SkyCoord` is not affected.

`superpixel` now gives different, correct results for functions such as `np.median` and `np.std`, and for `np.mean` if the map has a mask.
The default, `np.sum`, has not changed.

Arithmetic such as `aia * 2` now keeps the mask and uncertainty, which used to be dropped.

### These will give you an error or a warning

- `submap` now gives an error if the region is completely outside the map, instead of returning an empty map.
- `map.pixel_to_world` and `map.world_to_pixel` are deprecated. Use the same methods on `map.wcs`, which use plain numbers for pixels.
- `map.min`, `max`, `mean`, `std`, `dtype` and `ndim` are deprecated. Use `map.data` instead, with `np.nanmin` and similar functions for the statistics.
- `map.dimensions` is deprecated. Use `map.shape`, but note that the order is different (see below).
- `AIAMap(data, header)` is deprecated. Use `sunpy.map.Map(data, header)`, which has not changed.

If you write your own map classes, there are a few more changes to know about, which are listed in the [changelog](https://docs.sunpy.org/en/stable/whatsnew/changelog.html).

### Watch out for the order of x and y

The new tools from `NDCube` use array order, `(rows, columns)`, like NumPy.
The older `Map` methods still use `(x, y)`.

| `(rows, columns)`                | `(x, y)`                                          |
| -------------------------------- | ------------------------------------------------- |
| slicing, `map.shape` and `rebin` | `superpixel`, `resample` and `submap` with pixels |

Be careful with `rebin`, as it uses `(rows, columns)` even if you give it values in `u.pix`.

## What's next?

Solar data often has more than two dimensions, and we want to make it easier to work with images and multi-dimensional data together.
We are planning to make it possible to create a Map from a slice of an NDCube, and to make NDCube as easy to use as Map.

## Tell us what you think

We'd really love to hear how you get on.
If you have an idea, or find something that doesn't work, please [open an issue](https://github.com/sunpy/sunpy/issues) or come and [chat to us](https://sunpy.org/chat.html).

You can read more in [What's New in sunpy 8.1](https://docs.sunpy.org/en/stable/whatsnew/8.1.html).

## Thank you

A huge thank you to Alasdair Wilson, Stuart Mumford, Shane Maloney, Laura Hayes, and everyone else who wrote, reviewed and tested this.
