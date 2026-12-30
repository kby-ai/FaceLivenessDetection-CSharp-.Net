<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Liveness Detection SDK for C# and .NET

This repository demonstrates face liveness detection (face anti-spoofing) in C# and .NET using the KBY-AI Server SDK for Windows. It helps desktop and server applications verify that a real person, not a photo or screen, is being presented.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/face-liveness-detection)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Server) Features

  | Face Liveness Detection (this repository)      | Face Recognition |
  |------------------|------------------|
  | <b>Face Detection</b>        | Face Detection    |
  | <b>Face Liveness Detection</b>        | Face Recognition (Face Matching)    |
  | <b>Pose Estimation</b>        | Pose Estimation    |
  | <b>68-Point Face Landmark Detection</b>        | 68-Point Face Landmark Detection    |
  | <b>Face Quality Calculation</b>        | Face Quality Calculation        |
  | <b>Face Occlusion Detection</b>        | Face Occlusion Detection        |
  | <b>Eye Closure Detection</b>        | Eye Closure Detection       |
  | <b>Mouth Opening Check</b>        | Mouth Opening Check        |

### Face SDK (Server) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Linux](https://github.com/kby-ai/FaceLivenessDetection-Docker)    | Face Liveness Detection |
  | 2        | [Face Liveness Detection - Windows](https://github.com/kby-ai/FaceLivenessDetection-Windows)    | Face Liveness Detection |
  | ➡️        | <b>[Face Liveness Detection - C#](https://github.com/kby-ai/FaceLivenessDetection-CSharp-.Net)</b>    | <b>Face Liveness Detection</b> |
  | 4        | [Face Recognition - Linux](https://github.com/kby-ai/FaceRecognition-Docker)    | Face Recognition |
  | 5        | [Face Recognition - Windows](https://github.com/kby-ai/FaceRecognition-Windows)    | Face Recognition |
  | 6        | [Face Recognition - C#](https://github.com/kby-ai/FaceRecognition-CSharp-.NET)    | Face Recognition |

> Looking for the mobile version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Screenshots

<p float="left">
  <img alt="C# face liveness detection screenshot 1" src="https://github.com/user-attachments/assets/ca07c133-76f2-4bf8-b14b-4820c5bf25f3" width=400/>
</p>

## SDK License

This SDK requires a license for each machine it runs on.

- Send us the machine code returned by `getMachineCode` to request a license.

- Copy the `license.txt` file to the `bin\Debug\net8.0-windows` folder, as shown below:
![C# face liveness detection example](https://github.com/user-attachments/assets/fc1fe601-9038-4932-b177-9e2442f67415)

## 📞 Contact Us

For licensing, integration support, or custom development, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### 1. Initializing the SDK

**Step 1**

  Get the machine code and use it to request a license.
  ```c#
  textBoxMachineCode.Text = LiveSDK.GetMachineCode();
  ```

**Step 2**

  Activate the SDK with the license you received.
  ```c#
  int ret = LiveSDK.SetActivation(license);
  ```  
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 3**

  After activation, initialize the SDK.
  ```c#
  ret = LiveSDK.InitSDK("model1");
  ```
  The parameter is the path to the model.

  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 2. Enumerations and Structures

  - SDK_ERROR

    Return values of the `initSDK` and `setActivation` functions.

    | Feature| Value | Name |
    |------------------|------------------|------------------|
    | Successful activation or initialization        | 0    | SDK_SUCCESS |
    | License key error        | -1    | SDK_LICENSE_KEY_ERROR |
    | App ID error (not used in the server SDK)       | -2    | SDK_LICENSE_APPID_ERROR |
    | License expiration        | -3    | SDK_LICENSE_EXPIRED |
    | Not activated      | -4    | SDK_NO_ACTIVATED |
    | Failed to initialize SDK       | -5    | SDK_INIT_ERROR |

- FaceBox

    The output of the face detection function.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Face rectangle        | int    | x1, y1, x2, y2 |
    | Face liveness score (0 ~ 1)        | float    | liveness |
    | Face angles (-45 ~ 45)        | float    | yaw, roll, pitch |
    | Face quality (0 ~ 1)        | float    | face_quality |
    | Face luminance (0 ~ 255)       | float    | face_luminance |
    | Eye distance (pixels)       | float    | eye_dist |
    | Eye closure (0 ~ 1)       | float    | left_eye_closed, right_eye_closed |
    | Face occlusion (0 ~ 1)       | float    | face_occlusion |
    | Mouth opening (0 ~ 1)       | float    | mouth_opened |
    | 68-point facial landmarks        | float [68 * 2]    | landmarks_68 |

    > 68-point facial landmarks

    <img alt="68-point facial landmark diagram" src="https://user-images.githubusercontent.com/125717930/235560305-ee1b6a39-5dab-4832-a214-732c379cabfd.png" width=500/>

### 3. APIs

  All APIs are implemented in `LiveSDK.cs`.
  - Face Detection

    A single function detects faces and returns face liveness, face orientation (yaw, roll, pitch), face quality, facial occlusion, eye closure, mouth opening, and facial landmarks.

    Example:

    ```c#
    FaceBox[] faceBoxes = new FaceBox[10];
    int faceCount = LiveSDK.FaceDetection(pixels, imgBmp.Width, imgBmp.Height, faceBoxes, 10);
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` array allocated with `maxFaceCount` for storing the detected faces.
    * Maximum number of `FaceBox` objects.

    It returns the number of detected faces.

### 4. Thresholds

  The default liveness threshold is `0.6`.
