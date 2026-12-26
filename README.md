# SANTIGUI V2 — détecteur d’objets par IA

Application web autonome qui reconnaît les objets du quotidien depuis la caméra ou une photo, avec cadres colorés, noms en français et pourcentage de confiance. Toute l’analyse est **locale sur l’appareil** : aucune image n’est envoyée.

## Liens

- Application en ligne : https://issatenor2023-ui.github.io/santigui-v2/
- Dépôt GitHub : https://github.com/issatenor2023-ui/santigui-v2
- APK Android : https://github.com/issatenor2023-ui/santigui-v2/raw/main/apk/Santigui_V2.apk

## Fonctionnement

- Modèle **YOLOv8n** (Ultralytics, pré-entraîné sur COCO, 80 catégories) exporté en ONNX.
- Exécution sur le téléphone avec **ONNX Runtime Web** dans un Web Worker (WebGPU si disponible, sinon WebAssembly).
- Seuil de confiance réglable de 20 % à 80 %, liste des objets détectés, compteur de classes et vitesse d’analyse.
- Caméra avant/arrière, analyse de photo JPG/PNG/WebP, interface mobile sombre.
- Signature : **Editbyidriss2027**.

## Fichiers

- `index.html` : application complète (interface et moteur de détection intégré).
- `model/yolov8n.onnx` : modèle de détection.
- `ort/` : moteur ONNX Runtime Web.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` : installation comme application web.
- `apk/Santigui_V2.apk` : application Android.

## Avertissement

L’IA peut se tromper, surtout avec un seuil bas, des objets partiellement cachés, flous ou peu éclairés. Une absence de détection ne signifie pas qu’un objet n’est pas présent.
