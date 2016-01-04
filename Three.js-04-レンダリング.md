## WebGLRenderer
http://threejs.org/docs/#Reference/Renderers/WebGLRenderer

```js
var renderer = new THREE.WebGLRenderer({ antialias:true });// レンダラの初期化
renderer.setSize(1000, 1000);// renderer.setSize(width, height);
renderer.setClearColor( new THREE.Color(0xffffff) );/背景色
```
http://yoshiweb.github.io/labs/labs/webgl/threejs/04.html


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