# AI-Based Head-Cap Detection

![Domain](https://img.shields.io/badge/domain-Computer%20Vision%20%26%20PPE%20Detection-purple)
![Status](https://img.shields.io/badge/status-documentation%20%2F%20starter-blue)

A computer vision project focused on automated safety-compliance monitoring — detecting whether a person is wearing the required head covering / cap from camera images or video frames.

> *Note:* Tracked separately from **[smart-helmet-safety-system](https://github.com/twinklemeziah/smart-helmet-safety-system)**, which focuses on embedded hardware sensing.

---

## Computer Vision Pipeline

```mermaid
flowchart LR
    IMG["Image / Video Acquisition"] --> PRE["Preprocessing"]
    PRE --> DET["Object Detection"]
    DET --> CLS["Head-Cap / Compliance Classification"]
    CLS --> OUT["Result / Alert / Logging"]
```

## Repository Structure

```text
ai-head-cap-detection/
├── src/            # Training, inference, and preprocessing scripts
├── data/           # Dataset notes & annotation format (raw data gitignored)
├── models/         # Model metadata & export instructions (weights gitignored)
├── docs/           # Interview prep & evaluation metrics
├── LICENSE
└── README.md
```

> Large datasets and model weights (`.pt`, `.pth`, `.onnx`, `.weights`, `.h5`, `.tflite`) are excluded via `.gitignore`.

## Pending Details to Add

- [ ] Detection model architecture and framework used
- [ ] Dataset source, class definitions, and train/val/test split
- [ ] Preprocessing / augmentation steps
- [ ] Evaluation metrics (precision, recall, mAP, FPS) and sample outputs

## License

Released under the [MIT License](LICENSE).
