# Reelspace

Apka w przeglądarce telefonu: wgrywasz model 3D (albo robisz go ze zdjęcia), doklejasz zdjęcia, gify, wideo i rysunki, wybierasz ruch kamery i nagrywasz rolkę 9:16 na Instagram.

Strona: https://goryckikamil-dev.github.io/reelspace/

## Licencje zasobów
- `lib/*.wasm` to pliki .glb (CC0) z [Khronos glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets), zapisane z innym rozszerzeniem.
- `ai/m*.wasm`: model ISNet z pakietu `@imgly/background-removal-data` (AGPL-3.0), podzielony na części.
- `ai/d*.wasm`: Depth Anything ViT-S (Apache-2.0, eksport ONNX: fabio-sim/Depth-Anything-ONNX), skwantowany.
- `ai/ort-wasm-simd.wasm`: ONNX Runtime Web 1.17.3 (MIT).
