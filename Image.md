# Doc about the array format of the image
## Image Data Structure

To manipulate image, you will have to use an 'unsigned char *' which points to the pixel data. 
The pixel data consists of HEIGHT lines of WIDTH pixels, with each pixel consisting of N components. 
In our case, we will use N = 3 for RGB components.
The first pixel pointed to is top-left-most in the image.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171210679-1f662b91-2963-4258-8088-f3242b540dee.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/16139930/171420839-38593c04-012c-437e-93f3-52fe8e2f662c.png">
<img alt="Image matrix" src="https://user-images.githubusercontent.com/16139930/171210679-1f662b91-2963-4258-8088-f3242b540dee.png" width="550">
</picture>

Data is stored in an unsigned char buffer in row-order of a (WIDTH * HEIGHT * N) size.


<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171215394-31282ff2-4c9e-479f-9d59-b709cc91c287.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/16139930/171420795-ed17f434-4ce5-4341-b4e4-fb1a085c6f84.png">
<img alt="Data image buffer in c" src="https://user-images.githubusercontent.com/16139930/171215394-31282ff2-4c9e-479f-9d59-b709cc91c287.png" width="550">
</picture>


To sum up, with `data` representing the image in c:
```c
unsigned char* data;
```
You should keep in mind this mapping:

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171806987-0b8bc33e-f711-4d4e-9e82-f538c4358e9e.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/14878561/171676687-ecf4ae5c-170e-4108-a199-a4c34d581dd8.png">
<img alt="Illustration picture and array" src="https://user-images.githubusercontent.com/16139930/171215394-31282ff2-4c9e-479f-9d59-b709cc91c287.png" width="800">
</picture>


You have to use predefined functions to read and write images. 
```c
int read_image_data(const char *filename, unsigned char **data, int *width, int *height, int *nbChannels);
int write_image_data(const char *filename, unsigned char *data, int width, int height);
```
- filename: image file path
- data: unsigned char buffer in row-order of a (WIDTH * HEIGHT * nbChannels) size
- width: image width
- height: image height
- nbChannels: N components of each pixel




## pixelRGB structure (end Milestone 1: Tutorial)


We want a convenient solution to access pixels: it is easier to mention pixel at column X and row Y than the Nth pixel.
For this, we advise you to create a structure `pixelRGB` that will contain all 3 component values:
```c
typedef struct _pixelRGB {
  unsigned char R ;
  unsigned char G ;
  unsigned char B ;
} pixelRGB ;
```

You can then use this structure to manipulate pixels.
For instance, with this pseudo-code adapted from the image above (4 by 3 pixels, small image...), we have:
```c
pixelRGB* pixel1 = getPixel(0, 0); // top-left corner of the image
pixelRGB* pixel2 = getPixel(3, 1); // last pixel on the second row
```

Note that `pixel1` and `pixel2` are pointers.
They point at a structure that contains 3 `unsigned char`.
Thus, if the structure coincides with the array (cf image below), the pointer points at the first component `R`, and the structure encompasses the `G` and `B` components too.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171808441-f2438b4f-dfa2-4b5e-90f5-5b17e2ea0e45.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/16139930/171808460-c53d1c95-2018-4e7f-91e8-ce3146315b53.png">
<img alt="Illustration position of pixels" src="https://user-images.githubusercontent.com/16139930/171808460-c53d1c95-2018-4e7f-91e8-ce3146315b53.png" width="800">
</picture>

