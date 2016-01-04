## 主なジオメトリー

### 平面
http://threejs.org/docs/#Reference/Extras.Geometries/PlaneGeometry

```
var geometry = new THREE.PlaneGeometry( 5, 20, 32 );
var material = new THREE.MeshBasicMaterial( {color: 0xffff00, side: THREE.DoubleSide} );
var plane = new THREE.Mesh( geometry, material );
scene.add( plane );
```


### 立方体
http://threejs.org/docs/#Reference/Extras.Geometries/BoxGeometry
```
var geometry = new THREE.BoxGeometry( 1, 1, 1 );
var material = new THREE.MeshBasicMaterial( {color: 0x00ff00} );
var cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```


### 球体
http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry
```
var geometry = new THREE.SphereGeometry( 5, 32, 32 );
var material = new THREE.MeshBasicMaterial( {color: 0xffff00} );
var sphere = new THREE.Mesh( geometry, material );
scene.add( sphere );
```

### テキスト
http://threejs.org/docs/#Reference/Extras.Geometries/TextGeometry

### 円
http://threejs.org/docs/#Reference/Extras.Geometries/CircleGeometry

### 円柱
http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry

### ドーナツ
http://threejs.org/docs/#Reference/Extras.Geometries/TorusGeometry



