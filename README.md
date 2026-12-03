# Marker based WebAR
## NAME : V G SAIRAIMA
## REG NO: 212225040359

## AIM:

To create a marker-based WebAR application using MindAR and Three.js that detects an image marker, overlays an animated raccoon model and plays background music while the marker is visible.

## ALGORITHM:

Step 1: Start the program.
Step 2: Create a project folder and open it in VS Code.
Step 3: Install the Live Server extension.
Step 4: Create index.html and import the Three.js, GLTFLoader and MindAR libraries.
Step 5: Add a container for the camera view and a Start AR button.
Step 6: Initialize MindAR with the compiled marker file (raccoon.mind).
Step 7: Add lighting to the scene.
Step 8: Load the animated 3D model (scene.gltf) and set its scale and position.
Step 9: Attach the model to the marker anchor.
Step 10: Play the model's animation using AnimationMixer.
Step 11: Create a drum beat using the Web Audio API.
Step 12: Start the beat when the marker is found and stop it when the marker is lost.
Step 13: Start the camera and render the scene continuously.
Step 14: Run the program using Live Server and show the marker image to the camera.
Step 15: Stop the program.

## PROGRAM:
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Drummer Raccoon AR</title>
  <style>
    body { margin: 0; }
    #container { position: fixed; inset: 0; overflow: hidden; }
    #start { position: fixed; z-index: 10; left: 20px; top: 20px; padding: 14px 24px; }
  </style>
  <script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
      "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/",
      "mindar-image-three": "https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-three.prod.js"
    }
  }
  </script>
</head>
<body>
  <div id="container"></div>
  <button id="start">Start AR</button>

  <script type="module">
    import * as THREE from 'three';
    import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
    import { MindARThree } from 'mindar-image-three';

    const files = 'https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.2.5/examples/image-tracking/assets/band-example/';
    const button = document.querySelector('#start');

    button.onclick = async () => {
      button.disabled = true;
      button.textContent = 'Loading...';

      // Sound must be started from a click
      const audio = new AudioContext();
      await audio.resume();

      // Marker setup
      const mindar = new MindARThree({
        container: document.querySelector('#container'),
        imageTargetSrc: files + 'raccoon.mind'
      });
      const { renderer, scene, camera } = mindar;
      scene.add(new THREE.HemisphereLight(0xffffff, 0x888888, 3));

      // Animated model
      const gltf = await new GLTFLoader().loadAsync(files + 'raccoon/scene.gltf');
      gltf.scene.scale.set(0.1, 0.1, 0.1);
      gltf.scene.position.set(0, -0.4, 0);
      const anchor = mindar.addAnchor(0);
      anchor.group.add(gltf.scene);

      const mixer = new THREE.AnimationMixer(gltf.scene);
      mixer.clipAction(gltf.animations[0]).play();

      // Drum beat made in code, so no music file is needed
      function drum() {
        const osc = audio.createOscillator();
        const gain = audio.createGain();
        const now = audio.currentTime;
        osc.frequency.setValueAtTime(150, now);
        osc.frequency.exponentialRampToValueAtTime(50, now + 0.2);
        gain.gain.setValueAtTime(1, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
        osc.connect(gain).connect(audio.destination);
        osc.start(now);
        osc.stop(now + 0.3);
      }

      // Play only while the marker is visible
      let timer;
      anchor.onTargetFound = () => { timer = setInterval(drum, 500); };
      anchor.onTargetLost = () => { clearInterval(timer); };

      await mindar.start();
      button.remove();

      const clock = new THREE.Clock();
      renderer.setAnimationLoop(() => {
        mixer.update(clock.getDelta());
        renderer.render(scene, camera);
      });
    };
  </script>
</body>
</html>
```

## OUTPUT:

<img width="883" height="462" alt="Screenshot 2026-12-03 195547" src="https://github.com/user-attachments/assets/72fab3f6-baeb-4bad-b1b2-91f4f3cb3fcf" />

<img width="935" height="468" alt="Screenshot 2026-12-03 195703" src="https://github.com/user-attachments/assets/5015b1ac-fa75-45b3-a222-61ae4c5f4b8d" />


## RESULT:

Thus, a marker-based WebAR application was successfully created using MindAR and Three.js. The animated raccoon model was displayed when the image marker was detected, and the drum beat played while the marker was visible.

