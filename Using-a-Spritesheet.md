# Using a Spritesheet
A spritesheet is an image that has a lot of sprites to be used in a game. In this portion of the guide I will show how to load images into SDL2 and how to use spritesheets.

## Setup
In default SDL2 there are no libraries to load images. So we will be using [SDL_image](https://www.libsdl.org/projects/SDL_image/). Go to the linked website for installation instructions. We will also need to add -lSDL2_image to our linking flags for compilation in the Makefile in order to use the library.

## Library Initialization
```
int img_flags = IMG_INIT_JPG|IMG_INIT_PNG;
int img_init = IMG_Init(img_flags);
if((img_init&img_flags) != img_flags) {
	SDL_LogError(SDL_LOG_CATEGORY_APPLICATION,
				"Unable to initialize IMG: %s", IMG_GetError());
	return 1;
}
```
The img_flags are used to tell the library what types of images you are trying to import. For this demonstration I am initializing both JPG and PNG files although I am only using PNG files. The library is then initialized using IMG_Init() which is then checked to make sure it initialized correctly.

## Importing an Image
```
SDL_Texture *importToTexture(SDL_Renderer *renderer, char *path) {
    SDL_Surface *image = IMG_Load(path);
    if (image == NULL) {
        return NULL;
    }

    SDL_Texture *tex = SDL_CreateTextureFromSurface(renderer, image);
    SDL_FreeSurface(image);
    image = NULL;
    return tex;
}
```
Now here is the juicy stuff. We want to import a png image into an SDL_Texture. This is because Textures are a lot faster and can make use of hardware better than Surfaces. The image is first loaded in as a Surface and then using [SDL_CreateTextureFromSurface()](https://wiki.libsdl.org/SDL_CreateTextureFromSurface) we convert the surface into a texture. Then we free the surface so we don't have extra memory laying around and then we are free to use the texture. I wrapped this into a function which is above.

One more thing we will need before we can use the texture is how large the texture actually is. To find this we use a function called [SDL_QueryTexture()](https://wiki.libsdl.org/SDL_QueryTexture) like this `SDL_QueryTexture(img, NULL, NULL, &img_size.w, &img_size.h);` to get the width and height of the texture.

## Copying a Texture to the Renderer
To display your texture to the screen you must copy it to the renderer and then present the renderer. To do this use [SDL_RenderCopy()](https://wiki.libsdl.org/SDL_RenderCopy). It takes the place you want to put it in the renderer and the place in the texture that you are taking from. For now we will display the whole texture.
```
SDL_Rect location = {SCREEN.w/2-img_size.w/2, SCREEN.h/2-img_size.h/2, img_size.w, img_size.h};
SDL_RenderCopy(renderer, img, &img_size, &location);
```
The location might look complicated, however it is just centering the place where the image will be displayed on screen.

## Obtaining individual sprites
Now that you can get the whole spritesheet displaying, displaying a single sprite is just a matter of selectively copying from the spritesheet. To do this change the source location to have the width and the height of a single sprite, and then use the x and y coordinates in the SDL_Rect to select which sprite to use by incrementing them by the size of a single sprite in their corresponding directions.