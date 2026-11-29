# ARClient

A mobile AR viewer built in Unity 6 with AR Foundation, and the client of the XRQR protocol. It
scans a code that carries only an id, `XRQR:` followed by 26 characters, asks its trusted resolvers
for the model's signed metadata, verifies it, fetches and checks the glTF 2.0 model, loads it with
glTFast, and places it at its real size on a surface of the room. It is the team's mobile AR
project for the XRD course, and XRQR is its backend.

The scene is Unity's Mobile AR template, with the XRQR client added to it. The protocol core is a
C# port of the XRQR core library, tested on the XRQR conformance vectors.

## Authors

darioml22, Taggerkov, and Mario Cuéllar.

## Links

- **XRQR Backend:** [taggerkov/XRQR](https://gitlab.com/taggerkov/XRQR), the protocol, its
  specification, and the reference resolver
- **Proof of concept:** [GitLab Pages](https://xrqr-d3574c.gitlab.io/), the static resolver the
  shipped main list trusts, with two codes to scan
- **Example video:** [YouTube](https://youtu.be/DBckqWgo8uo)

## Third-Party Code

- [glTFast](https://github.com/Unity-Technologies/com.unity.cloud.gltfast) and [KTX for
  Unity](https://github.com/Unity-Technologies/com.unity.cloud.ktx), Apache-2.0, from the Unity
  registry: loading the models and their KTX textures
- [unity.webp](https://github.com/netpyoung/unity.webp), MIT, from OpenUPM: decoding the WebP
  thumbnails
- [BouncyCastle](https://github.com/bcgit/bc-csharp), MIT, in `Assets/XRQR/Plugins/`: Ed25519
- [ZXing.Net](https://github.com/micjahn/ZXing.Net), Apache-2.0, in `Assets/Plugins/`: decoding
  the QR codes
- AR Foundation, ARCore, ARKit, the XR Interaction Toolkit, and the Universal Render Pipeline, from
  the Unity registry, at the versions in `Packages/manifest.json`

The conformance vectors in `Assets/XRQR/Tests/Editor/Vectors/` are from the XRQR repository,
AGPL-3.0-or-later, as their README records.

## Third-Party Assets

- Unity's Mobile AR template, in `Assets/MobileARTemplateAssets/`, and the XR Interaction
  Toolkit's starter assets, in `Assets/Samples/`, under the [Unity Companion
  License](https://unity.com/legal/licenses/unity-companion-license)

## Technical

| Path | Content |
|---|---|
| `Assets/Scenes/SampleScene.unity` | The AR scene, the only one in the build, with the `XRQR Client` object |
| `Assets/XRQR/Runtime/Core` | The protocol core: codes, ids, paths, resolver entries, metadata and its strict Ed25519 signature, and the model's check against it, with no Unity dependency |
| `Assets/XRQR/Runtime/Unity` | The client: the QR scanner on the AR camera's frames, the lookup across the trusted resolvers, the state kept between sessions, the panel, the glTFast loader, and placement through the template's object spawner |
| `Assets/XRQR/Resources/xrqr-main-list.json` | The main list of trusted resolvers shipped with the app, which holds the proof of concept |
| `Assets/XRQR/Tests/Editor` | The edit mode tests: the conformance vectors, copied from the XRQR tag the client follows, and the online lookups against the proof of concept |
| `Assets/Editor/AndroidBuild.cs` | The command-line Android build |
| `Assets/MobileARTemplateAssets`, `Assets/Samples` | Unity's Mobile AR template and the XR Interaction Toolkit samples it builds on |

The client follows the XRQR Specification, draft 0.7. Its vectors come from XRQR v0.7.0-alpha,
and they are unchanged up to v0.8.0-alpha.

## Building

Open the project in Unity 6000.6.7f1 with the Android module. The edit mode tests run from the
Test Runner, or from the command line:

```bash
Unity -batchmode -projectPath . -runTests -testPlatform EditMode
```

The online tests need the network and run only when selected, with
`-testFilter Xrqr.Tests.OnlineTests`. The Android APK builds to `Builds/Android/ARClient.apk`, or
to the path given by `-buildOutput`:

```bash
Unity -batchmode -quit -projectPath . -buildTarget Android -executeMethod AndroidBuild.Build
```
