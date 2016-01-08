## DirectionalLight
方向を決めて光を当てる  
http://threejs.org/docs/#Reference/Lights/DirectionalLight
```js
var directionalLight = new THREE.DirectionalLight( 0xffffff, 0.5 );
directionalLight.position.set( 0, 1, 0 );
scene.add( directionalLight );
```
https://yoshiweb.github.io/labs/html/threejs/basic/08-1.html


## AmbientLight
自然光のように全体的に光を当てる  
http://threejs.org/docs/#Reference/Lights/AmbientLight
```js
var light = new THREE.AmbientLight( 0x404040 ); // soft white light
scene.add( light );
```
https://yoshiweb.github.io/labs/html/threejs/basic/08-2.html


## SpotLight
一部だけ光を当てる  
http://threejs.org/docs/#Reference/Lights/SpotLight
```js
// white spotlight shining from the side, casting shadow

var spotLight = new THREE.SpotLight( 0xffffff );
spotLight.position.set( 100, 1000, 100 );

spotLight.castShadow = true;

spotLight.shadowMapWidth = 1024;
spotLight.shadowMapHeight = 1024;

spotLight.shadowCameraNear = 500;
spotLight.shadowCameraFar = 4000;
spotLight.shadowCameraFov = 30;

scene.add( spotLight );
```
https://yoshiweb.github.io/labs/html/threejs/basic/08-3.html


## その他
http://threejs.org/docs/#Reference/Lights/HemisphereLight
http://threejs.org/docs/#Reference/Lights/Light
http://threejs.org/docs/#Reference/Lights/PointLight