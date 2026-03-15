# three-orbit-control
A JavaScript library for creating interactive 3D orbit controls with Three.js.

## What is it?
This library provides a simple and customizable way to add orbit controls to your Three.js scenes. It allows users to rotate, zoom, and pan your 3D models with ease.

## Installation
To install, run `npm install three-orbit-control` or `yarn add three-orbit-control`. Then, import the library into your JavaScript file: `import OrbitControl from 'three-orbit-control';`.

## Usage
Create an instance of the `OrbitControl` class, passing in your camera and renderer.domElement:
```javascript
const orbitControl = new OrbitControl(camera, renderer.domElement);
```
You can then add the control to your animation loop:
```javascript
function animate() {
  requestAnimationFrame(animate);
  orbitControl.update();
  renderer.render(scene, camera);
}
```
## Example
Here's a quick example to get you started:
```javascript
import * as THREE from 'three';
import OrbitControl from 'three-orbit-control';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('canvas'),
  antialias: true
});

const orbitControl = new OrbitControl(camera, renderer.domElement);

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);

function animate() {
  requestAnimationFrame(animate);
  orbitControl.update();
  renderer.render(scene, camera);
}
animate();
```