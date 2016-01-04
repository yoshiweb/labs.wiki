# カメラ設定

## PerspectiveCamera

http://threejs.org/docs/#Reference/Cameras/PerspectiveCamera

```
var camera = new THREE.PerspectiveCamera( 45, width / height, 1, 1000 );
scene.add( camera );
```
* fov — 画角 Camera frustum vertical field of view.
* aspect — アスペクト比 Camera frustum aspect ratio.
* near — レンダリングする範囲（近） Camera frustum near plane.
* far — レンダリングする範囲（遠） Camera frustum far plane.


```
var camera = new THREE.PerspectiveCamera( 45, width / height, 1, 1000 );
camera.position = new THREE.Vector3(0, 0, 8); //カメラの位置
camera.lookAt(new THREE.Vector3(0, 0, 0));// カメラを向ける方向
scene.add( camera );
```


## その他のカメラ
http://threejs.org/docs/#Reference/Cameras/Camera
http://threejs.org/docs/#Reference/Cameras/CubeCamera
http://threejs.org/docs/#Reference/Cameras/OrthographicCamera
