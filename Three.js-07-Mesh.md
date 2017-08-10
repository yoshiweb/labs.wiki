# Three.js 07 メッシュ（物体）

http://threejs.org/docs/#Reference/Objects/Mesh

```js
var geometry = new THREE.BoxGeometry( 1, 1, 1 );
var material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
var mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
```

```js
Mesh( geometry, material )
```

* geometry — An instance of Geometry.
* material — An instance of Material (optional).

