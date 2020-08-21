## PIXI Containers and mainContainer

- `PIXI.Container` is a display object that can include additional display objects and/or containers (I think of it as a movieClip)
- dCollage bootstraps itself with a `mainContainer` which is added to the PIXI application `stage` by default in the `initPIXI` function
- from `main.ts` you can add display objects to `mainContainer`; these can be sprites, graphics, or other containers

## DCollage Prebuilt Components Library

- Components should be barreled up into a single `COMP` import, in addition "prebuilt componenents" that come with the boilerplate are double-barreled (shame on me) and available via `COMP.LIB`
- if you follow this pattern you can create a new component by:

  `const newComponent = COMP.LIB.prebuiltComponentName({prebuiltComponentPropsObject})`

  or for a component you've created outside of the library:

  `const myNewComponent = COMP.myComponentName({myComponentPropsObject})`

- The component function will return a module object which will include a `container` for components that have a visual aspect
- Add this container to the existing `mainContainer` or any container you create like so:

  `mainContainer.addChild(newComponent.container);`

- This allows for components to have a discreet "rendered" container as well as any logic and exposed functions the returned module object has available
- It is key to note that components are functional modules rather than classes but this doesn't mean you couldn't use classes if you wanted to. See for more info: [The Revealing Module Pattern in Javascript](https://gist.github.com/zcaceres/bb0eec99c02dda6aac0e041d0d4d7bf2)


## Eventing and Application Access

- Currently events are all handled via callbacks; this has been sufficient for basic projects but a more robust pub-sub/eventBus is on the roadmap
- At times you may want/need to access the PIXI Application instance; in this case you can tweak the bootstrapping function to `window.APP = bootstrapApp({ spriteSheets, sounds });` exposing the `APP` in the global space via window; this is helpful in the event that you want to freeze the app, say for a game PAUSE or something `window.APP.stop();` from within a nested component
