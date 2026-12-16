# Runtime libraries

Download the Windows runtime from the GitHub release into `cpu\`:

https://github.com/Faceplugin-ltd/FaceRecognition-Windows/releases/tag/latest

The release holds two editions — **Lite** and **Plus**. Pick one, and put the files
**directly** in `cpu\`, not in a nested folder.

Expected files (CPU only; there is no `gpu\` package):

- `FaceRecognitionSDK.dll`
- `onnxruntime.dll`
- `onnxruntime_providers_shared.dll`
- `fpmodels\det.fpx`
- `fpmodels\lmk.fpx`
- `fpmodels\attr.fpx`
- `fpmodels\recog.fpx`

Recognition-only servers need these four models.

Then `python app.py`. `sdk.py` puts `lib\cpu` on `PATH`.
