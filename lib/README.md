# Runtime libraries

Download `runtime.zip` from the GitHub release and extract it into `cpu\`:

https://github.com/Faceplugin-ltd/FaceRecognition-Windows/releases/tag/latest

Put the files **directly** in `cpu\`, not in a nested folder.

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
