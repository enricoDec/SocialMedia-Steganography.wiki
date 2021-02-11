Every pixel in a (digital) picture can be defined by the values of its color channels. In this example, three color channels (RGB) are sufficient. With a color depth of 24 Bit, every color channel is represented by one byte. Neither of these boundaries are necessary for the base logic of RandomLSB, but they make it easier to explain the algorithm.

## 1 Pixel == 1 Bit
RandomLSB interprets every Pixel as 1 Bit of information. The bit-value of a pixel can be determined with the following formula:

```
R = red channel
G = green channel
B = blue channel

bitValue = (R + G + B) mod 2
```

For example, the color (Hex: #33FF99) has the RGB-values of 51, 255 and 153 and represents a Bit with the value of 1:

```
R = 51
G = 255
B = 153

bitValue = (459) mod 2 = 1
```

There are different ways to determine it, but the sum of the color channel is always a number that is either even or uneven.

## Flipping pixels

To change the information a pixel represents, only one of its parts (one color channel) needs to be changed by 1. For this example, we subtract 1 from the red channel and determine the bit-value of the pixel again to see if it's flipped:

```
R = 51 - 1 = 50
G = 255
B = 153

bitValue = (458) mod 2 = 0
```

And that's it. One Bit of information is manipulated to represent a different value than before.

**The channel to change as well as subtraction or addition of 1 can be chosen at random, the "PixelBit" will still flip.**

To prevent visible changes, the algorithm should consider overflow and only subtract from channels with maximum values (Green in this example) as well as only add to channels with a value of 0.

## Naive Statistics

### Visible change
With only 24-Bit depth RGB, the amount of possible color-combinations is

(2<sup>8</sup>)<sup>3</sup> = 16.777.216

As we change the color value by only 1 (if necessary), the change should not be detectable by human eyes. With greater depth or more channels (e.g. Alpha), the change becomes even smaller in comparison (though the alpha channel should not be used, because the presence of a hidden message is more evident if a fully transparent pixel has different color values).

### Value changes

#### By comparison
If compared with the original, the encoded picture will have computer-detectable value changes (of course). But if the image has a well rounded range of colors, only about half of the pixels need to be flipped in order to hide information in them. 

This means, that if the positions of important pixels are determined by some mask, a decoder without that mask would only extract about half of the hidden information. They would also not know the correct order of their extraction.

#### By color palette
An (original) RGB-image containing only 1 color (with no nuances) has a color palette of 1. After encoding information in it by randomly picking color channels and subtraction / addition (see above), the color palette could consist of 7 colors (worst case, but very likely). As the picture still looks like it only has one color, the large color palette could raise suspicion in an observant viewer.

If the image has a medium to large range of colors with shading (as in nuances), like most photographs do, the higher amount of colors should not be noticed. Additionally, some of the "new" colors may already exist, leaving the palette unchanged.

#### By storage size
The algorithm increases the storage size of the picture by a noticable margin. This increase can be roughly linked to the ratio of [Amount of pixels] / [Amount of colors]. The closer this ratio is to 1, the less the images size will increase. There are more factors to consider, like the distribution of colors and shades, but the ratio can serve as a well-educated guess. Below are some graphs to illustrate the increase of size when encoding an increasing amount of Bytes into an image.

![graphs](https://user-images.githubusercontent.com/46007883/107690878-00967580-6cab-11eb-910a-dcb478c77b67.png)