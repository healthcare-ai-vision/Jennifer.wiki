## Reading Material and Lectures
The curriculum focused on the transition from foundational neural networks to modern **Convolutional Neural Architectures** used in real-time computer vision.

* **[Darknet Framework](https://pjreddie.com/darknet/):** Explored this open-source framework written in C and CUDA, which served as the original foundation for YOLO models.
* **[ImageNet Fundamentals](https://www.image-net.org/):** Studied the role of the ImageNet database in benchmarking CNNs and enabling modern transfer learning.
* **[Ultralytics Ecosystem](https://docs.ultralytics.com/):** Leveraged official documentation to understand the end-to-end workflow for deploying state-of-the-art vision models.


## Key Concepts Learned
This module bridged the gap between theoretical architecture and clinical application in healthcare informatics.
### Data Management with Roboflow
* **Platform Utility:** Used [**Roboflow**](https://app.roboflow.com/) for dataset exploration, preprocessing, and managing the skin lesion image library.

### CNN Architectures & Evolution
* **Attention Mechanisms:** Studied the **[C2PSA (Channel-to-Pixel Self-Attention)](https://docs.ultralytics.com/reference/nn/modules/block/#ultralytics.nn.modules.block.C2PSA)** module in YOLO11, which captures global dependencies crucial for identifying irregular borders in lesions.

### YOLO Operational Modes & Tasks
* **[Workflow Modes](https://docs.ultralytics.com/modes/):** Understanding the functional differences between **Train, Val, Predict, Export,** and **Track**.
* **[Computer Vision Tasks](https://docs.ultralytics.com/tasks/):** Differentiation between classification, detection, segmentation, and pose estimation.

## Assignment

* **Explore Dataset:** Utilize **[Roboflow (skin-ga5ww)](https://app.roboflow.com/cxrdataset/skin-ga5ww/)** to understand:
    * Type of images and number of samples.
    * Class definitions and dataset splits.
    * Potential imbalances or architectural challenges.
* **Model Training:** * Implement a classification model using YOLOv8 or YOLOv11 via the **[Ultralytics framework](https://github.com/ultralytics/ultralytics)**.
    * Execute training on Kaggle or Google Colab using available GPU acceleration.
* **Implementation Reference:** Consult **[sample classification code](https://docs.ultralytics.com/tasks/classify/)** for notebook configuration and training logic.





Find it [here!](https://github.com/healthcare-ai-vision/Jennifer/tree/ff02aa70316599e3bdbf65ac5849fc8ee3a65642/Week%203)