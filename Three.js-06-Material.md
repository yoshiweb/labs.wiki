# Three.js 06 マテリアル（素材）

## MeshBasicMaterial
http://threejs.org/docs/#Reference/Materials/MeshBasicMaterial  
フラットなポリゴンをレンダリングします。  
ワイヤーフレームとしてメッシュを描画するには、単に真の「ワイヤーフレーム」プロパティを設定します。  

```js
var geometry = new THREE.BoxGeometry( 1, 1, 1 );
var material = new THREE.MeshBasicMaterial( { color: 0x00ff00, wireframe:true } );
var cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```
https://yoshiweb.github.io/labs/html/threejs/basic/06-1-1.html
https://yoshiweb.github.io/labs/html/threejs/basic/06-1-2.html


```js
MeshBasicMaterial( parameters )
```
* color — geometry color in hexadecimal. Default is 0xffffff.
* map — Set texture map. Default is null 
* aoMap — Set ambient occlusion map. Default is null 
* specularMap — Set specular map. Default is null.
* alphaMap — Set alpha map. Default is null.
* envMap — Set env map. Default is null.
* fog — Define whether the material color is affected by global fog settings. Default is true.
* shading — Define shading type. Default is THREE.SmoothShading.
* wireframe — render geometry as wireframe. Default is false.
* wireframeLinewidth — Line thickness. Default is 1.
* wireframeLinecap — Define appearance of line ends. Default is 'round'.
* wireframeLinejoin — Define appearance of line joints. Default is 'round'.
* vertexColors — Define how the vertices gets colored. Default is THREE.NoColors.
* skinning — Define whether the material uses skinning. Default is false.
* morphTargets — Define whether the material uses morphTargets. Default is false.




## MeshLambertMaterial
http://threejs.org/docs/#Reference/Materials/MeshLambertMaterial  
陰影のあるポリゴンを描画（非光沢）

```js
var geometry = new THREE.BoxGeometry( 1, 1, 1 );
var material = new THREE.MeshLambertMaterial( { color: 0x00ff00 } );
var cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```
https://yoshiweb.github.io/labs/html/threejs/basic/06-2-1.html
https://yoshiweb.github.io/labs/html/threejs/basic/06-2-2.html

```js
MeshLambertMaterial(parameters)
```

* color — Line color in hexadecimal. Default is 0xffffff.
* map — Sets the texture map. Default is null 
* specularMap — Set specular map. Default is null.
* alphaMap — Set alpha map. Default is null.
* envMap — Set env map. Default is null.
* fog — Define whether the material color is affected by global fog settings. Default is false.
* wireframe — Render geometry as wireframe. Default is false (i.e. render as smooth shaded).
* wireframeLinewidth — Controls wireframe thickness. Default is 1.
* wireframeLinecap — Define appearance of line ends. Default is 'round'.
* wireframeLinejoin — Define appearance of line joints. Default is 'round'.
* vertexColors — Define how the vertices gets colored. Default is THREE.NoColors.
* skinning — Define whether the material uses skinning. Default is false.
* morphTargets — Define whether the material uses morphTargets. Default is false.



## MeshPhongMaterial
http://threejs.org/docs/#Reference/Materials/MeshPhongMaterial  
陰影のあるポリゴンを描画





## MeshNormalMaterial
http://threejs.org/docs/#Reference/Materials/MeshNormalMaterial  
カメラに対する法線方向によって表面の色が変化する法線材質  
https://yoshiweb.github.io/labs/html/threejs/basic/06-4-1.html  

## マテリアルコンテンツ
http://threejs.org/docs/#Reference/Constants/Materials  

* THREE.FrontSide — 表面だけ描画
* THREE.BackSide — 裏面だけを描画
* THREE.DoubleSide — 両面を描画