---
name: mimic
description: >-
  Build an interactive motion-tracking experience in this MediaPipe Unity
  project. Use when the user (often a designer) asks to create, prototype, or
  add a webcam-driven interaction powered by body pose, hands, gestures, face,
  object, or segmentation tracking — for entertainment, advertising, art,
  fitness, installations, or games. Teaches how to reuse the plugin's sample
  scenes and hook custom interaction logic into them safely.
---

# mimic — build interactions on MediaPipe Unity

This skill turns the clean **MediaPipe Unity Plugin** sample project into a custom,
real-time interactive experience. You are the **builder**; the user is usually a
**designer** with an idea ("make my hand throw fireballs", "a mascot that copies the
player", "count jumping jacks", "blur everyone but the speaker"). Your job: translate
that idea into a working Unity scene by reusing an existing sample as the camera +
tracking backbone and adding a small interaction component on top.

Works in Claude Code (invoke with `/mimic`) and is plain markdown any coding agent can read.

---

## Step 0 — Ask the designer first (required)

**Do not write code yet.** Run a short intake (a few quick questions, then propose a
concrete interaction back before building). Cover these four dimensions:

1. **Tracking type** — what does the camera need to follow?
   Body pose · hands · gestures · face · object · segmentation. → picks the sample scene + task API.
2. **2D or 3D** — does the motion drive 2D sprites/UI or 3D world objects? → decides how landmarks map.
3. **Purpose / context** — entertainment, advertisement, fitness, art, installation, game? → sets tone and what "done" looks like.
4. **Output / feedback** — what actually moves/responds? A character rig, particles/VFX, UI counters, audio, game logic, shader effects?

Then restate the interaction in one or two sentences and confirm before implementing.
Keep the loop tight — designers want to see it move, not fill out a form.

---

## Step 1 — Pick your starting scene

Every tracking type already has a working sample scene under
`Assets/MediaPipeUnity/Samples/Scenes/`. Open the matching one, confirm the webcam feed
works in Play mode, **then** add interaction logic. Do not build a scene from scratch.

| Tracking type | Scene folder | Runner script | Tasks namespace | Result type (key fields) |
|---|---|---|---|---|
| Body pose | Pose Landmark Detection | `PoseLandmarkerRunner.cs` | `Mediapipe.Tasks.Vision.PoseLandmarker` | `PoseLandmarkerResult` — `poseLandmarks`, `poseWorldLandmarks` |
| Hands | Hand Landmark Detection | `HandLandmarkerRunner.cs` | `Mediapipe.Tasks.Vision.HandLandmarker` | `HandLandmarkerResult` — `handLandmarks`, `handWorldLandmarks`, `handedness` |
| Gestures | Hand Landmark Detection (Gesture Recognizer task) | hand runner variant | `Mediapipe.Tasks.Vision.GestureRecognizer` | `GestureRecognizerResult` — `gestures`, `handedness`, `handLandmarks` |
| Face mesh | Face Landmark Detection | `FaceLandmarkerRunner.cs` | `Mediapipe.Tasks.Vision.FaceLandmarker` | `FaceLandmarkerResult` — `faceLandmarks`, `faceBlendshapes`, `facialTransformationMatrixes` |
| Face box | Face Detection | `FaceDetectorRunner.cs` | `Mediapipe.Tasks.Vision.FaceDetector` | `DetectionResult` — `detections` |
| Objects | Object Detection | `ObjectDetectorRunner.cs` | `Mediapipe.Tasks.Vision.ObjectDetector` | `DetectionResult` — `detections` |
| Segmentation | Image Segmentation | `ImageSegmenterRunner.cs` | `Mediapipe.Tasks.Vision.ImageSegmenter` | `ImageSegmenterResult` — `confidenceMasks`, `categoryMask` |

All runners subclass `VisionTaskApiRunner<T>`
(`Assets/MediaPipeUnity/Samples/Common/Scripts/VisionTaskApiRunner.cs`). The scene's
**Solution** GameObject holds the runner; **Bootstrap** initializes asset loading + GPU;
`ImageSourceProvider` supplies the webcam frame; a `Screen` shows the feed.

---

## Step 2 — The integration pattern (core)

The runner already does all the hard work (camera → MediaPipe → result every frame). You
add behaviour by **tapping the result stream**, not by editing the detection pipeline.

### How results arrive
- Set the runner's **Running Mode = LIVE_STREAM** (default for the webcam samples). In this
  mode the runner calls a method `OnXxxOutput(<Result> result, Image image, long timestamp)`
  every time a result is ready.
- ⚠️ **This callback runs on a NON-main thread** (MediaPipe's worker thread). This is the
  single most important rule. The plugin itself only ever calls `annotationController.DrawLater(result)`
  here, which copies data under a lock and defers the actual Unity work to `LateUpdate`. You must
  do the same: **never touch the Unity API (Transform, Instantiate, GameObject, etc.) inside the
  callback.** Copy plain numbers into a buffer, then act on them in `Update()` on the main thread.

### Recipe
1. **Create your own component** in its own folder, e.g. `Assets/<MyInteraction>/MyInteraction.cs`,
   with your own namespace.
   - **asmdef gotcha:** the sample runners live in the `Mediapipe.Unity.Sample` assembly
     (`Assets/MediaPipeUnity/Samples/Mediapipe.Unity.Sample.asmdef`). If your script is in a
     different assembly, the one-line runner hook below **won't see your type**. Easiest fix:
     put your interaction folder **under `Assets/MediaPipeUnity/Samples/`** so it joins that
     assembly. (Alternatively add an asmdef that the Samples asmdef references.)
2. **Expose a static instance + a `ProcessResult` entry point** (thread-safe snapshot only).
3. **Apply the snapshot in `Update()`** (main thread; safe to move Transforms, spawn objects, etc.).
4. **Register with ONE line** inside the runner's `OnXxxOutput(...)` method, next to the existing
   `DrawLater` call:
   ```csharp
   MyNamespace.MyInteraction.Instance?.ProcessResult(result);
   ```

### Template (generic — adapt the indices/logic to the interaction)
```csharp
using Mediapipe.Tasks.Vision.PoseLandmarker; // or HandLandmarker / FaceLandmarker / ...
using UnityEngine;

namespace MyInteraction
{
  public class MyInteraction : MonoBehaviour
  {
    public static MyInteraction Instance { get; private set; }

    // Snapshot buffer — written on the callback thread, read on the main thread.
    private readonly float[] _x = new float[33];
    private readonly float[] _y = new float[33];
    private readonly float[] _v = new float[33];
    private readonly object _lock = new object();
    private bool _hasData;

    private void Awake() => Instance = this;
    private void OnDestroy() { if (Instance == this) Instance = null; }

    // Called on a NON-main thread. Copy primitives only. No Unity API here.
    public void ProcessResult(PoseLandmarkerResult result)
    {
      if (result.poseLandmarks == null || result.poseLandmarks.Count == 0) return;
      var lm = result.poseLandmarks[0].landmarks;
      if (lm == null || lm.Count < 33) return;

      lock (_lock)
      {
        for (int i = 0; i < lm.Count; i++)
        {
          _x[i] = lm[i].x;
          _y[i] = lm[i].y;
          _v[i] = lm[i].visibility ?? 1f;
        }
        _hasData = true;
      }
    }

    // Main thread: safe to move Transforms, Instantiate, drive UI/VFX/audio, etc.
    private void Update()
    {
      if (!_hasData) return;
      lock (_lock)
      {
        // ... read _x/_y/_v and drive your scene here ...
      }
    }
  }
}
```

Then in the scene: add an empty GameObject, attach `MyInteraction`, press Play.

---

## Landmark reference

Coordinates in `*Landmarks` (normalized) are image-space: **x,y in [0,1], y points DOWN**, origin
top-left. To use as a Unity direction, **flip y** (`worldY = -imageY`); for a mirror/selfie effect,
**negate x**. `*WorldLandmarks` are in **meters**, origin near the hips — use these for 3D.

Each landmark has `x, y, z` plus nullable `visibility` and `presence` (`float?`). **Gate on
visibility** (e.g. skip a limb when `visibility < 0.5f`) to avoid jitter when a part leaves frame.

**Pose — 33 landmarks** (subject's left/right):
`0` nose · `11/12` shoulders L/R · `13/14` elbows · `15/16` wrists · `23/24` hips · `25/26` knees · `27/28` ankles.

**Hands — 21 landmarks per hand:**
`0` wrist · `4` thumb tip · `8` index tip · `12` middle tip · `16` ring tip · `20` pinky tip.
Use `handedness` to tell left from right.

**Face — 468 landmarks** (478 with irises); use `faceBlendshapes` for expressions (smile, blink, jaw).

### Two everyday recipes
```csharp
// Joint angle in degrees from 3 landmarks (e.g. hip-knee-ankle = knee bend).
static float Angle(Vector3 a, Vector3 b, Vector3 c)
  => Vector3.Angle(a - b, c - b);

// Limb direction in Unity space from 2 landmarks (flip y; optional mirror x).
static Vector3 Dir(float fromX, float fromY, float toX, float toY, bool mirrorX = true)
{
  float dx = toX - fromX, dy = toY - fromY;
  if (mirrorX) dx = -dx;
  var d = new Vector3(dx, -dy, 0f);
  return d.sqrMagnitude < 1e-8f ? Vector3.zero : d.normalized;
}
```

---

## 2D vs 3D mapping

**2D** (sprites, UI, rigged 2D characters):
- Map normalized landmarks to screen/canvas space, or drive sprite/UI `Transform`s directly.
- For a rigged 2D character: capture each bone's rest rotation + rest aim (`transform.right`) at
  `Start`, then each frame set `bone.rotation = Quaternion.FromToRotation(restAim, limbDir) * restRot`.
  Self-calibrates from the rest pose, so no hand-tuned angle offsets. Remember y is down → flip it.
- Smooth with framerate-independent slerp: `t = 1f - Mathf.Exp(-responsiveness * Time.deltaTime)`.

**3D** (world objects, 3D rigs, IK):
- Use `poseWorldLandmarks` (meters, hip-centred) for stable proportions free of perspective.
- Drive joint rotations or place IK targets at the world landmark positions; scale/offset into
  your scene as needed.

---

## Scene & build essentials

- **Keep the sample's plumbing.** Bootstrap, `ImageSourceProvider`, and `Screen` must stay in the
  scene — they provide the camera frame and display. You only add your component + the one-line hook.
- **Running Mode = LIVE_STREAM** is what fires the `OnXxxOutput` callback. (IMAGE/VIDEO modes call
  `DrawNow` on the main thread instead — the samples handle those inline in the runner coroutine.)
- **Inference Mode = CPU** for the standard Windows/macOS desktop builds (the prebuilt libs are CPU-only).
- **Asset Loader Type** — `Local` works in the Editor; switch to `StreamingAssets` for device builds
  (Android/iOS) and ship the model `.bytes` files in `Assets/StreamingAssets/`.
- **Unity 2022.3 or newer** (this project is verified on Unity 6 / 6000.3.x).

---

## Workflow checklist

1. **Intake** — ask the four questions (tracking · 2D/3D · purpose · output); restate and confirm.
2. **Pick scene** — open the matching sample from the table; confirm the webcam feed plays.
3. **Write the interaction component** — own folder under `Assets/MediaPipeUnity/Samples/…`, static
   `Instance`, thread-safe `ProcessResult` snapshot, apply in `Update()`.
4. **Hook it** — add `Your.Instance?.ProcessResult(result);` in the runner's `OnXxxOutput`.
5. **Recompile** — focus the Editor (or Ctrl+R); confirm a clean Console.
6. **Play & tune** — verify in frame; expose thresholds/smoothing/mirror toggles in the Inspector
   for the designer to dial in.
