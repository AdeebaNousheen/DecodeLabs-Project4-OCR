# 🤖 DecodeLabs AI Internship – Project 4

### 🌟 Project Overview

This project demonstrates **Optical Character Recognition (OCR)** using Python to extract printed text from images and convert it into machine-readable information.

Using OpenCV and Tesseract OCR, the project explores image preprocessing techniques and evaluates how preprocessing can improve text recognition performance.

### 🎯 Project Objectives

- Extract printed text from an input image.
- Perform image preprocessing using OpenCV.
- Convert images into grayscale.
- Apply noise reduction and thresholding.
- Implement text extraction using Tesseract OCR.
- Calculate and compare OCR confidence scores.
- Improve text recognition through enhanced preprocessing.

### 🛠️ Technologies & Libraries

| Technology    | Purpose                  |
| ------------- | ------------------------ |
| Python        | Programming language     |
| OpenCV        | Image processing         |
| Pytesseract   | Python interface for OCR |
| Tesseract OCR | Text recognition engine  |
| NumPy         | Image array processing   |
| Matplotlib    | Image visualization      |
| Google Colab  | Development environment  |

### ⚙️ Implementation Workflow

**1. Image Upload 📥**

Upload the input image containing printed English text.

**2. Image Preprocessing 🖼️**

- Convert the original image into grayscale.
- Apply Gaussian blur.
- Apply adaptive thresholding.

**3. OCR Extraction 🔍**

Use Tesseract OCR to extract machine-readable text from the processed image.

**4. Improved Preprocessing 🚀**

- Upscale the grayscale image using cubic interpolation.
- Apply median filtering.
- Apply Otsu thresholding.

**5. Confidence Evaluation 📊**

Calculate word-level OCR confidence scores and compare the original and improved preprocessing results.

### 📈 Performance Results

| Evaluation             |           OCR Confidence |
| ---------------------- | -----------------------: |
| Original preprocessing |                   78.95% |
| Improved preprocessing |                   95.36% |
| Improvement            | +16.41 percentage points |

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Original-78.95%25-orange?style=for-the-badge](https://img.shields.io/badge/Original-78.95%25-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Improved-95.36%25-brightgreen?style=for-the-badge](https://img.shields.io/badge/Improved-95.36%25-brightgreen?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Benchmark-PASSED-success?style=for-the-badge](https://img.shields.io/badge/Benchmark-PASSED-success?style=for-the-badge)" />
\</p>

The improved preprocessing method exceeded the project's 80% confidence benchmark.

*Note: OCR confidence represents Tesseract's word-level confidence scores. It does not independently establish actual text recognition accuracy.*


### 📸 Project Screenshots & Visual Evidence

**1. Original Input Image**

![Original Input Image](DecodeLabs_Project4_OCR/OCR_Evidence%20-%201.jpeg)

**2. Image Preprocessing**

![Image Preprocessing](DecodeLabs_Project4_OCR/OCR_Evidence%20-2.jpeg)

**3. Original OCR Extraction**

![Original OCR Extraction](DecodeLabs_Project4_OCR/OCR_Evidence%20-3.jpeg)

**4. Improved OCR Processing**

![Improved OCR Processing](DecodeLabs_Project4_OCR/OCR_Evidence%20-%204%20.jpeg)

**5. OCR Confidence Comparison**

![OCR Confidence Comparison](DecodeLabs_Project4_OCR/OCR_Evidence%20-%205%20.jpeg)

**6. Complete OCR Project Animation**

![OCR Project Animation](DecodeLabs_Project4_OCR/OCR%20Evidence%20-6%20.gif)

### 📂 Repository Structure

```text
DecodeLabs-Project4-OCR/
│
├── README.md
│
└── DecodeLabs_Project4_OCR/
    ├── DecodeLabs_AI_Project4_OCR_Recognition.ipynb
    ├── OCR Evidence -6 .gif
    ├── OCR_Evidence - 1.jpeg
    ├── OCR_Evidence -2.jpeg
    ├── OCR_Evidence -3.jpeg
    ├── OCR_Evidence - 4 .jpeg
    └── OCR_Evidence - 5 .jpeg
```

### ▶️ How to Run the Project

1. Open the project notebook in Google Colab.
2. Install the required Python libraries and Tesseract OCR.
3. Upload an input image.
4. Execute the image preprocessing cells.
5. Run the OCR extraction process.
6. Compare the original and improved confidence scores.

### 🏁 Conclusion

This project demonstrates the practical implementation of OCR using Python, OpenCV and Tesseract. It highlights the importance of image preprocessing in improving text extraction quality and evaluates the performance through confidence-score comparison.

The improved pipeline achieved **95.36% OCR confidence**, exceeding the specified 80% benchmark.

---

### 👩‍💻 Author

**Adeeba Nousheen**

🎓 B.Tech – Artificial Intelligence & Machine Learning

🔗 [GitHub Profile](https://github.com/AdeebaNousheen)

📌 DecodeLabs AI Internship | Project 4

---

\<p align="center">
&#x20; ⭐ If you find this project useful, consider starring this repository!
\</p>
