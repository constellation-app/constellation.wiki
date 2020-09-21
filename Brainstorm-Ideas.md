# Purpose of this page

The following are brainstorm ideas that could be made into issues for discussion further on. Some ideas that are already issues may come off from there and back onto this page if there isn't a willingness to investigate them for the foreseeable future.

Note that issues are not in any priority order.

# Ideas

## [Convert undo and redo to plugins](https://github.com/constellation-app/constellation/issues/334)

## Increasing the flexibility of the Animation Framework

Animations hold a graph write lock for their duration and can only make changes to the graph itself on each frame. It would be nice to extend the framework to allow the following:

* Animations that only hold read locks (might sound strange, see the next point)
* Animations that can make anon-graph visual changes. In particular, direction indicators could be re-implemented in this manner, which would be nice as they could then be moved out of the base level GL renderer.
* Animations that con be interacted with. This is tricky and would either require that they keep giving up their lock, or that there is some capacity to share a lock with the event handler.

## JOGL Alpha Blending of Icons

When a foreground icon is displayed on a background icon, even if both colours are light, the alpha blending function that is applied appears to make the boundary region darker than both colours. This seems not to be an issue with the blending itself, but rather the JOGL utility method for placing icons on textures that appears to be doing something like pre-multiplying colour channels by the alpha channel. It may be the case that to solve this issue we should manually load icons into a texture with just vanilla GL statements.

## Rewrite Shaders to conform with Label Shader

The re-write of the Label Shader involved a more streamlined approach to the dataflow through the OpenGL pipeline, a greater deal of care taken in determining which parts of the shader work was being done, and a commitment to verbose commenting. The label shader is demonstrably faster at rendering the same content than previous versions, other shaders should be rewritten with the same considerations in mind.

## Faster Animations

Presently animations are slightly slower, particularly on large graphs. This is because animations now hold a graph lock and use the visual manager to update the renderer (making them agnostic to the particular method visualisation), whereas previously the would write to open GL buffers directly.

Nevertheless, this shouldn't be that much slower. In principle it should be possible to analyse the flow of an animation and optimise it for faster performance.

## Anti-Aliasing the Graph Texture

Anti-aliasing has been disabled in the OpenGL renderer since the visual framework rewrite. This is because it was being performed in an old, non-recommended manner, was hampering performance and was causing artifacts and problems on machines where AA was not explicitly enabled on the graphics card.

Providing support for proper anti-aliasing would be desirable. The correct place to do this would be on the intermediate texture that the graph is draw to, which is then later drawn to the screen. When we draw tho this texture, we should enable multi-sampling. This needs further investigation into both its visual and performance ramification.

