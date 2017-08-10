# Three.js 04 レンダリング

## WebGLRenderer
http://threejs.org/docs/#Reference/Renderers/WebGLRenderer

```js
var renderer = new THREE.WebGLRenderer({ antialias:true });
renderer.setSize( window.innerWidth, window.innerHeight );
renderer.setClearColor( new THREE.Color(0xffffff) );/背景色
```
https://yoshiweb.github.io/labs/html/threejs/basic/04-1.html
https://yoshiweb.github.io/labs/html/threejs/basic/04-2.html


```js
WebGLRenderer( parameters )
```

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

WebGLに対応してないとき、Canvasで描画
```js
function webglAvailable() {
    try {
        var canvas = document.createElement( 'canvas' );
        return !!( window.WebGLRenderingContext && (
            canvas.getContext( 'webgl' ) ||
            canvas.getContext( 'experimental-webgl' ) )
        );
    } catch ( e ) {
        return false;
    }
}

if ( webglAvailable() ) {
    renderer = new THREE.WebGLRenderer();
} else {
    renderer = new THREE.CanvasRenderer();
}
```