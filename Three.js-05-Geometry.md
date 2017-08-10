# Three.js 05 ジオメトリー（形）

## 平面
http://threejs.org/docs/#Reference/Extras.Geometries/PlaneGeometry

```js
var geometry = new THREE.PlaneGeometry( 5, 20, 32 );
var material = new THREE.MeshBasicMaterial( {color: 0xffff00, side: THREE.DoubleSide} );
var plane = new THREE.Mesh( geometry, material );
scene.add( plane );
```
https://yoshiweb.github.io/labs/html/threejs/basic/05-1.html

```js
PlaneGeometry(width, height, widthSegments, heightSegments)
```
* width — Width along the X axis.
* height — Height along the Y axis.
* widthSegments — Optional. Default is 1. 
* heightSegments — Optional. Default is 1.


## 立方体
http://threejs.org/docs/#Reference/Extras.Geometries/BoxGeometry

```js
var geometry = new THREE.BoxGeometry( 1, 1, 1 );
var material = new THREE.MeshBasicMaterial( {color: 0x00ff00} );
var cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```
https://yoshiweb.github.io/labs/html/threejs/basic/05-2.html

```js
BoxGeometry(width, height, depth, widthSegments, heightSegments, depthSegments)
```
* width — Width of the sides on the X axis.
* height — Height of the sides on the Y axis.
* depth — Depth of the sides on the Z axis.
* widthSegments — Optional. Number of segmented faces along the width of the sides. Default is 1.
* heightSegments — Optional. Number of segmented faces along the height of the sides. Default is 1.
* depthSegments — Optional. Number of segmented faces along the depth of the sides. Default is 1.



## 球体
http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry

```js
var geometry = new THREE.SphereGeometry( 5, 32, 32 );
var material = new THREE.MeshBasicMaterial( {color: 0xffff00} );
var sphere = new THREE.Mesh( geometry, material );
scene.add( sphere );
```
https://yoshiweb.github.io/labs/html/threejs/basic/05-3.html

```js
SphereGeometry(radius, widthSegments, heightSegments, phiStart, phiLength, thetaStart, thetaLength)
```
* radius — sphere radius. Default is 50.
* widthSegments — number of horizontal segments. Minimum value is 3, and the default is 8.
* heightSegments — number of vertical segments. Minimum value is 2, and the default is 6.
* phiStart — specify horizontal starting angle. Default is 0.
* phiLength — specify horizontal sweep angle size. Default is Math.PI * 2.
* thetaStart — specify vertical starting angle. Default is 0.
* thetaLength — specify vertical sweep angle size. Default is Math.PI.


## テキスト
http://threejs.org/docs/#Reference/Extras.Geometries/TextGeometry

## 円
http://threejs.org/docs/#Reference/Extras.Geometries/CircleGeometry

## 円柱
http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry

## ドーナツ
http://threejs.org/docs/#Reference/Extras.Geometries/TorusGeometry



