## WebGLRenderer
http://threejs.org/docs/#Reference/Renderers/WebGLRenderer

```js
var renderer = new THREE.WebGLRenderer({ antialias:true });// レンダラの初期化
renderer.setSize(1000, 1000);// renderer.setSize(width, height);
renderer.setClearColor( new THREE.Color(0xffffff) );/背景色
```
http://threejs.org/docs/#Manual/Introduction/Creating_a_scene

```js
WebGLRenderer( parameters )
```

* parameters is an optional object with properties defining the renderer's behaviour. The constructor also accepts no parameters at all. In all cases, it will assume sane defaults when parameters are missing.
* canvas — A Canvas where the renderer draws its output.
* context — The RenderingContext context to use.
* precision — Shader precision. Can be "highp", "mediump" or "lowp". Defaults to "highp" if supported by the device.
* alpha — Boolean, default is false.
* premultipliedAlpha — Boolean, default is true.
* antialias — Boolean, default is false.
* stencil — Boolean, default is true.
* preserveDrawingBuffer — Boolean, default is false.
* depth — Boolean, default is true.
* logarithmicDepthBuffer — Boolean, default is false.



## CanvasRenderer
http://threejs.org/docs/#Reference/Renderers/CanvasRenderer