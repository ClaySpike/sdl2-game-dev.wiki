# SDL2 Window Creation

Window creation in SDL2 is fairly simple, however a few things are required for it to work.
* Create the window
* Poll Events
* Draw to the screen
* After exiting Quitting and Destroying used systems

## Creating the window
```
SDL_Window *window;
SDL_Renderer *renderer;
Uint32 window_flags = SDL_RENDERER_ACCELERATED | SDL_RENDERER_PRESENTVSYNC;
if (SDL_CreateWindowAndRenderer(
		SCREEN.w, SCREEN.h,
		window_flags, &window,
		&renderer)) {
	SDL_LogError(SDL_LOG_CATEGORY_APPLICATION,
				"Couldn't create window and renderer: %s", SDL_GetError());
	return 1;
}
```
This is the block of code that creates the window. At the top are 3 variables being defined.
* window: this is the actual window that will be displayed. In SDL2 it is not used very much unless the window is being manipulated.
* renderer: this is what you will draw to, and is what you will be interacting with the most.
* window_flags: this is the set of window and renderer flags that we want to have set. Because we are using [SDL_CreateWindowAndRenderer()](https://wiki.libsdl.org/SDL_CreateWindowAndRenderer) we combine the [SDL_WindowFlags](https://wiki.libsdl.org/SDL_WindowFlags) and the [SDL_RendererFlags](https://wiki.libsdl.org/SDL_RendererFlags).

After those variables are defined we create the Window and Renderer using [SDL_CreateWindowAndRenderer()](https://wiki.libsdl.org/SDL_CreateWindowAndRenderer). The parameters of which are as follows
* SCREEN.w: this is the width of the window that you want, if your game is fullscreen then you will want this to be the width of the display
* SCREEN.h: this is the height of the window that you want, if your game is fullscreen then you will want this to be the height of the display
* window_flags: these are the flags that we defined above
* &window: this is the pointer to the window variable that we just initialized. It is being fed into the function so the window can actually be created
* &renderer: this is the pointer to the renderer variable that we just initialized. It is being fed into the function so the renderer can actually be created

## Poll Events
The reason that you need to poll events is that if you don't some Operating Systems will see your program as not responding (because it isn't). This is mitigated by very basic event polling, a benefit to which is that we can make the window close when you hit the close button.
```
SDL_Event e;
while (SDL_PollEvent(&e)) {
	if (e.type == SDL_QUIT) {
		run = 0;
		break;
	}
}

if (!run) {
	break;
}
```
Above is the code used to poll events. This is inside the main loop of the game, which in my case is a while loop that runs while run > 0.

To poll events you need to use a command called [SDL_PollEvent()](https://wiki.libsdl.org/SDL_PollEvent). This will set the [SDL_Event](https://wiki.libsdl.org/SDL_Event) that you give it to be the next available event.