## PIXI Documentation

PIXIJS has excellent documentation and community support. Here are some important resources.

- [Main Documentation](https://pixijs.download/dev/docs/index.html)
- [Examples](https://pixijs.io/examples/#/demos-basic/)
- [Filter (Shader Library) Documentation](https://pixijs.io/pixi-filters/docs/)
- [Article About Custom Filters / Shaders ](http://blog.cjgammon.com/pixijs-filters)

## PIXI Containers and mainContainer

- `PIXI.Container` is a display object that can include additional display objects and/or containers (I think of it as a movieClip)
- dCollage bootstraps itself with a `mainContainer` which is added to the PIXI application `stage` by default in the `initPIXI` function
- from `main.ts` you can add display objects to `mainContainer`; these can be sprites, graphics, or other containers

## dCollage Prebuilt Components Library

- Components should be barreled up into a single `COMP` import, in addition "prebuilt components" that come with the boilerplate are double-barreled (shame on me) and available via `COMP.LIB`
- if you follow this pattern you can create a new component by:

  `const newComponent = COMP.LIB.prebuiltComponentName({prebuiltComponentPropsObject})`

  or for a component you've created outside of the library:

  `const myNewComponent = COMP.myComponentName({myComponentPropsObject})`

- The component function will return a module object which will include a `container` for components that have a visual aspect
- Add this container to the existing `mainContainer` or any container you create like so:

  `mainContainer.addChild(newComponent.container);`

- This allows for components to have a discreet "rendered" container as well as any logic and exposed functions the returned module object has available
- It is key to note that components are functional modules rather than classes but this doesn't mean you couldn't use classes if you wanted to. See for more info: [The Revealing Module Pattern in Javascript](https://gist.github.com/zcaceres/bb0eec99c02dda6aac0e041d0d4d7bf2)

## Making Components
If you choose, you can follow the existing component pattern or extend it or ignore it.
- A simple example can be found in `./src/components/exampleComponent` this directory can be duplicated  - various type and export names can be updated, functions can be added as needed, and you are good to go
- The most basic requirements: your ComponentPops accept a pos object if you want to adjust the position of your component's internal container, your component function returns a reference to its internal container
- Secondary requirements: your component function returns a `reset` function, and an `update` function - these aren't necessary but they've come in handy so far
- The `update(delta)` function for each component can be "registered" for each component instance in `./src/main.ts` this will assure that it gets called every tick -- alternatively you can nest components in such a way that a "controller" or "manager" component has its `update` registered in `main.ts` but its managed components have their updates called by the "manager" -- this can help with conditional updates, etc.
- Make your component directories right in `./src/components`
- Each component has a directory who's name matches the export name of the module
- Each component directory has an `index.ts` and its export is added to the barrel file at `./src/components/index.ts`
- If you want to submit a useful component to the library please do it via individual PR

## TypeScript

- TypeScript is a thing
- Each component module has a unique interface named after its component which defines which functions are returned by and can be called on the component module instance
- Each component module has a `ComponentProps` type (sometimes default, sometimes unique)
- Beyond that it's up to you how tight to go with TS

## Path Alias and Relative Paths
- `@src/` will get you to the root of the project -- no need to `../../../` your way to `constants` or `assets` just `@src/contstants` and `@src/assets`

## Eventing and Application Access

- Currently events are all handled via callbacks; this has been sufficient for basic projects but a more robust pub-sub/eventBus is on the roadmap
- At times you may want/need to access the PIXI Application instance; in this case you can tweak the bootstrapping function to `window.APP = bootstrapApp({ spriteSheets, sounds });` exposing the `APP` in the global space via window; this is helpful in the event that you want to freeze the app, say for a game PAUSE or something `window.APP.stop();` from within a nested component
