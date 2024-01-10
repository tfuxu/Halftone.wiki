### Main options:

**Dither Algorithm**

Choose between three available dither algorithms:
- Floyd-Steinberg
- Riemersma
- Bayer (ordered)

**Color Amount**

Select how many colors the image should contain (max: 256)

**Convert To**

Convert image to a different format. Useful if the original image was saved as JPEG, because dithered images tend to become bigger if saved as JPEG than if saved in formats utilizing lossless or hybrid compression techniques.

### Adjustments:

![image-adjust-brightness-symbolic](https://raw.githubusercontent.com/tfuxu/Halftone/main/data/icons/scalable/actions/image-adjust-brightness-symbolic.svg) **Brightness**

Set image brightness. To restore the original setting, set brightness to `0`. (min: -100; max: 100)

![image-adjust-contrast-symbolic](https://github.com/tfuxu/Halftone/blob/main/data/icons/scalable/actions/image-adjust-contrast-symbolic.svg) **Contrast**

Set image contrast. To restore the original setting, set contrast to `0`.  (min: -100; max: 100)

### Image Size:

![image-adjust-size-symbolic](https://raw.githubusercontent.com/tfuxu/Halftone/main/data/icons/scalable/actions/image-adjust-size-symbolic.svg) **Image Size**

Resize the image in order to better see the dithering effect. If you want to change image height independently to width, turn off `Keep aspect ratio` switch, as it is turned on by default.

> **Note**
> It is recommended to resize high-res images, as dithering might be almost invisible on them.