# Doc about the array format of the image
## Image Data Structure

To manipulate image, you will have to use an 'unsigned char *' which points to the pixel data. 
The pixel data consists of HEIGHT lines of WIDTH pixels, with each pixel consisting of N components. 
In our case, we will use N = 3 for RGB components.
The first pixel pointed to is top-left-most in the image.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171210679-1f662b91-2963-4258-8088-f3242b540dee.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/16139930/171420839-38593c04-012c-437e-93f3-52fe8e2f662c.png">
<img alt="Shows an illustrated sun in light color mode and a moon with stars in dark color mode." src="https://user-images.githubusercontent.com/16139930/171210679-1f662b91-2963-4258-8088-f3242b540dee.png" width="550">
</picture>

Data is stored in an unsigned char buffer in row-order of a (WIDTH * HEIGHT * N) size.


<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/16139930/171215394-31282ff2-4c9e-479f-9d59-b709cc91c287.png">
<source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/16139930/171420795-ed17f434-4ce5-4341-b4e4-fb1a085c6f84.png">
<img alt="Shows an illustrated sun in light color mode and a moon with stars in dark color mode." src="https://user-images.githubusercontent.com/16139930/171215394-31282ff2-4c9e-479f-9d59-b709cc91c287.png" width="550">
</picture>


To sum up, with `data` representing the image in c:
```c
unsigned char* data;
```
You should keep in mind this mapping:

![Illustration picture and array](https://user-images.githubusercontent.com/14878561/171676687-ecf4ae5c-170e-4108-a199-a4c34d581dd8.png)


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
