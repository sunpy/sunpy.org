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
`NDData` can keep an image together with its units, mask and uncertainty, but it does not provide the tools needed to work with solar coordinates.
The SunPy project wrote and maintained those tools itself, as part of `Map`.

At the same time, the SunPy project was also developing [`ndcube`](https://docs.sunpy.org/projects/ndcube/), a package for data with any number of dimensions and a WCS that describes them.
For example, this could be a series of images in time, or a spectrum at every point in an image, where the WCS also describes an additional time or wavelength axis, respectively.
The [first version of `ndcube`](../2018/2018-02-25-ndcube.rst) was released in 2018 for data with a FITS WCS.
A [major redesign](../2021/2021-10-29_sunpy_31_ndcube_20.rst) followed in 2021, which moved it to the shared [Python interface for WCS](https://zenodo.org/record/1188875) (known as APE 14), so that it could work with other types of WCS too.
Packages such as `dkist`, `irispy-lmsal`, `sunraster` and Astropy's `specutils` now use it.

In `sunpy` 8.1, we have brought the two together: `Map` is now built on `NDCube`.
This gives `Map` some new features, and means that future improvements to these shared tools can benefit both maps and cubes.
In the longer term, we hope it will make it easier to work with images and multi-dimensional data together.

This is a big change to how `Map` works inside, but we have tried to keep the effect on users small.
Maps are still created and plotted in the same way, and most code should keep working.
However, some things have changed.
In this blog post we want to explain what we have done, why we have done it, and what it means for you.

## What has changed?

Inside `sunpy`, the `Map` class used to be built directly on `NDData`.
There is now one more layer in between:

| Before           | `sunpy` 8.1                 |
| ---------------- | --------------------------- |
| `Map` → `NDData` | `Map` → `NDCube` → `NDData` |

`NDCube` now looks after the general jobs, such as slicing, cropping, arithmetic and reprojecting.
`Map` adds the solar parts on top, such as support for different instruments, the position of the observer, the solar radius, and solar plotting.

You still make and plot a map in exactly the same way:

```python
import sunpy.map
from sunpy.data.sample import AIA_171_IMAGE

aia = sunpy.map.Map(AIA_171_IMAGE)
aia.plot()
```

## Why did we do this?

**New features for maps.**
`Map` gets tools that `NDCube` already had, such as slicing, without us having to write them again.

**Less code to look after.**
We had two versions of many of the same things, such as reprojecting and arithmetic.
Now we can maintain this code in one place and all users benefit.

**A shared way of working.**
Maps and cubes now share many of the same methods.
For example, `crop` works on both.
This means that functions which accept a NDCube object should now also accept a Map.

**A better base for the future.**
Solar data often has more than two dimensions.
With maps and cubes sharing the same base, we plan to continue to make it easier to move between them.
Features we are planning include being able to make a Map from a slice of an NDCube and improving the interface of NDCube to bring it closer in usability to Map.

** need to add more

## What new things can I do?

You can now **slice** a map, just like a NumPy array:

```python
cutout = aia[260:460, 680:880]  # rows, then columns
```

The new map knows where it is on the Sun, so it still plots correctly.
As with a NumPy array, the slice shares its data with the original map, so use `copy.deepcopy(cutout)` if you want to change one without changing the other.

You can **crop** around any number of points:

```python
import astropy.units as u
from astropy.coordinates import SkyCoord

points = SkyCoord([-600, -100, 150] * u.arcsec, [-500, 200, -250] * u.arcsec, frame=aia.coordinate_frame)
cropped = aia.crop(*points)
```

This gives you the smallest rectangle of pixels that contains all of the points.
`submap` is still there too, and is the best choice when you want a box between two corners.

You can make a map smaller by averaging blocks of pixels with **`rebin`**:

```python
smaller = aia.rebin((4, 4))  # 1024 x 1024 becomes 256 x 256
```

You can **change the units** of the data:

```python
from sunpy.data.sample import HMI_LOS_IMAGE

hmi = sunpy.map.Map(HMI_LOS_IMAGE)
hmi_tesla = hmi.to(u.T)  # gauss to tesla
```

You can **update the WCS** of a map, and its metadata is updated to match:

```python
new_wcs = aia.wcs.deepcopy()
new_wcs.wcs.crpix = [10, 20]
aia_shifted = sunpy.map.Map(AIA_171_IMAGE)
aia_shifted.wcs = new_wcs
```

More methods and operations on Map now propagate the masks and uncertainties.

**Link to table in docs**

## What does this mean for me?

If you use `sunpy` for your science, you get new tools, and most of your code should keep working.
Many of the changes only give a warning, so your code will still run and you can update it when you have time.
We suggest reading the list below, especially the part about `map.wcs`.

If you work with multi-dimensional data, maps and cubes now have more in common, so what you know about one will often help you with the other.

If you use `Map`, please test your code with 8.1 and let us know how it goes!
The more feedback we get the better we can make Map and NDCube for everyone.
There are some notes for you [below](#if-you-write-your-own-map-classes).

Just note that we'll continue to support 8.0 with bugfixes and dependency updates for at least the next 6 months, and longer if needed.
If you don't want to upgrade yet, but run into a bug on 8.0 please let us know!

## What might break?

We've worked hard to keep this list short, and most of the changes have a simple fix.

### These can change your results without an error

### These will give you an error or a warning

### Watch out for the order of x and y

## How did we do it?

This has been a long time coming!
The first attempt started back in April 2024.
By the time we came back to it, `sunpy` had changed so much that the old branch was really hard to update, and it was too big to review.

A huge thank you to Alasdair Wilson, Stuart Mumford, Shane Maloney and everyone else who wrote, reviewed and tested this (maybe add more people here too?)

## What's next?

This is the start of bringing maps and cubes closer together.
Add in some more things here.

## Tell us what you think

We'd really love to hear how you get on.
If you have an idea, or find something that doesn't work, please [open an issue](https://github.com/sunpy/sunpy/issues) or come and [chat to us](https://sunpy.org/chat.html).

You can read more in [What's New in sunpy 8.1](https://docs.sunpy.org/en/stable/whatsnew/8.1.html).
