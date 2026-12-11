# PhytoSense – Tamil Traditional Plant Health Guide

A GitHub Pages static website with bilingual UI, browser-side ONNX inference integration, a cautious traditional plant-care information library, local scan history, and user-set watering reminders.

## Important model integration note

This project is wired for ONNX Runtime Web and expects:
- `model.onnx`: a MobileNetV2 image-classification model exported to ONNX
- `labels.json`: class labels in the exact output-index order
- Input tensor: `[1, 3, 224, 224]`, RGB, ImageNet normalization
- Output: one logits/probabilities vector with one value per class

The configured Hugging Face repository URL is a candidate source, **not a guarantee that its repository currently contains an ONNX file with this exact interface**. Verify the model files and preprocessing before public release. If the repository does not provide compatible ONNX files, export the pretrained PyTorch checkpoint to ONNX and host the two files in a public Hugging Face model repo or GitHub Release. Then edit `MODEL_URL` and `LABELS_URL` at the top of `app.js`. Do not claim inference works until tested with real images.

## Publish with Android phone

1. Download and extract the ZIP.
2. Create a public GitHub repository named `PhytoSense-Tamil-Traditional-AI`.
3. Upload all files and folders in this ZIP to the repository root (not the ZIP itself).
4. Open repository **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for deployment. Expected URL:
   `https://tamilselvan391396-prog.github.io/PhytoSense-Tamil-Traditional-AI/`

## Features
- English/Tamil interface
- Photo selection and camera capture on supported Android browsers
- ONNX Runtime Web model inference (requires compatible model files and internet for first model download)
- Device-local scan history
- User-configured watering schedule reminders
- PWA shell and service worker

## Limitations and safety
- PlantVillage-trained classifiers are limited to their training labels and may perform poorly on field photos, mixed symptoms, different lighting, and crops outside the dataset.
- A classifier output is not a confirmed diagnosis. Show low-confidence results as uncertain and seek TNAU/KVK or plant-pathologist confirmation.
- The traditional botanical library is educational information, not a disease-specific prescription. It deliberately does not invent dosage, mixing ratios, or claim cures. Neem/Nochi/Pungam are not universal cures for plant pathogens.
- Water reminders are schedules only. The app does not measure soil moisture or autonomously know when a crop needs water.
- Browser notifications may not run if the browser is closed or the device restricts background activity.
- No API key, server, Render, Railway, or Cloudflare is required for the static frontend itself.
