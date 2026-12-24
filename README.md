# CV6 -- Computer Vision Lab

This repository contains individual practical assignments completed as
part of the Computer Vision laboratory.

## Practical 1: Grayscale Image Conversion and Analysis

**Deadline:** 26 December 2026\
**Notebook:** `practical1_MillindAmb.ipynb`\
**Platform:** Google Colab\
**Libraries:** OpenCV, NumPy, Matplotlib, Pandas

### Aim

To develop a Python-based image-processing application using OpenCV that
reads colour images, converts them into grayscale, and analyses their
pixel-intensity statistics.

### Problem scenario

A university document-management system needs to digitise photographs,
scanned documents, and other visual records. Before further processing,
such as Optical Character Recognition (OCR), images are converted into
grayscale. This practical analyses differences in brightness and
contrast using pixel statistics and intensity histograms.

### Instructor-provided dataset

Use only the images supplied by the instructor in the Google Drive
folder named `image-data-set`.

The three images provided for this practical are:

  Image file         Description
  ------------------ ---------------------------
  `01_cat.webp`      Cat portrait
  `02_rocket.webp`   Outdoor rocket photograph
  `03_page.webp`     Printed document/page

Do not replace these images with images from external sources.

### Practical tasks

1.  Read and display the three original colour images.
2.  Convert each image to grayscale using OpenCV.
3.  Implement manual grayscale conversion using the weighted RGB
    formula.
4.  Display the OpenCV and manually generated grayscale images.
5.  Calculate minimum, maximum, mean, and standard deviation for
    grayscale pixel intensities.
6.  Generate intensity histograms.
7.  Compare OpenCV and manual weighted grayscale conversion.
8.  Compare weighted conversion with equal-weight RGB conversion.
9.  Identify the images with the highest and lowest
    standard-deviation-based contrast.

### Grayscale formulas

**Weighted RGB conversion**

\[ Gray = 0.299R + 0.587G + 0.114B \]

**Equal-weight RGB conversion**

\[ Gray = `\frac{R + G + B}{3}`{=tex} \]

### Statistical parameters

  -----------------------------------------------------------------------
  Parameter                           Purpose
  ----------------------------------- -----------------------------------
  Minimum intensity                   Smallest pixel intensity in the
                                      grayscale image

  Maximum intensity                   Largest pixel intensity in the
                                      grayscale image

  Mean intensity                      Average pixel intensity; an
                                      indicator of average brightness

  Standard deviation                  Measures the spread of pixel
                                      intensities and is used as an
                                      indicator of overall contrast
  -----------------------------------------------------------------------

### Expected outputs

-   Original colour images
-   OpenCV grayscale images
-   Manual weighted grayscale images
-   Equal-weight grayscale images
-   Statistical comparison table
-   Grayscale intensity histograms
-   OpenCV-versus-manual comparison
-   Experimental observations and conclusion
-   Answers to the analytical questions

# Practical 2: RGB Channel Extraction and Visualization

**Subject:** Computer Vision  
**Practical Number:** 02  
**Deadline:** 26 December 2026  
**Tools:** Python, Google Colab, OpenCV, NumPy, Matplotlib, Pandas

---

## 1. Objective

To implement RGB channel extraction and visualization using Python and OpenCV, analyse individual colour-channel intensities, reconstruct colour images, and perform green colour segmentation using RGB and HSV colour spaces.

## 2. Theory

The RGB colour model represents a digital image using three individual colour channels:

- **Red (R):** Represents red intensity.
- **Green (G):** Represents green intensity.
- **Blue (B):** Represents blue intensity.

Each channel generally contains intensity values ranging from 0 to 255 for an 8-bit image. Combining these three channels produces the original colour image.

OpenCV uses BGR channel ordering by default, so images are converted into RGB format for correct visualization using Matplotlib.

HSV (Hue, Saturation and Value) is another colour representation that separates colour information from brightness. It is useful for colour-based segmentation and object detection.

## 3. Problem Scenario

An agricultural monitoring system receives photographs containing vegetation, soil, buildings and other objects.

The system needs to identify potential green vegetation regions automatically. Colour-channel analysis and segmentation techniques are used to identify and analyse green regions in images.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV | Image processing and colour-space conversion |
| NumPy | Array manipulation and numerical calculations |
| Matplotlib | Image visualization and histograms |
| Pandas | Statistical comparison tables |
| Google Colab | Notebook execution environment |

## 5. Dataset

The practical uses the images supplied by the instructor in the designated `image-data-set` folder.

The selected images are used to demonstrate colour-channel extraction, reconstruction and segmentation.

**Note:** The supplied colour-wheel and astronomical images are useful for demonstrating colour analysis, but they are not a substitute for actual agricultural vegetation images when evaluating vegetation-detection accuracy.

## 6. Implementation

The following operations are implemented in the Google Colab notebook:

### 6.1 Image Upload and Reading
- Upload instructor-provided images.
- Read colour images using OpenCV.
- Convert BGR images into RGB format.

### 6.2 RGB Channel Extraction
- Extract Red, Green and Blue channels independently.
- Display individual channels in grayscale.
- Understand the intensity distribution of each channel.

### 6.3 Channel Intensity Analysis
- Calculate the mean intensity of Red, Green and Blue channels.
- Generate individual channel histograms.
- Analyse the colour composition of each image.

### 6.4 Image Reconstruction
- Combine the extracted RGB channels using NumPy.
- Reconstruct the original colour image.
- Verify reconstruction using `np.array_equal()`.

### 6.5 RGB-Based Green Segmentation
- Identify green-dominant pixels using the condition:

  `G > R AND G > B`

- Generate a binary segmentation mask.
- Display the detected green regions.

### 6.6 RGB to HSV Conversion
- Convert RGB images into HSV colour space using OpenCV.
- Understand Hue, Saturation and Value components.

### 6.7 HSV-Based Green Segmentation
- Define lower and upper HSV threshold values.
- Apply `cv2.inRange()` to identify green regions.
- Generate and display binary segmentation masks.
- Apply masks to the original images.

### 6.8 Segmentation Comparison
- Compare RGB and HSV segmentation results.
- Calculate detected pixel counts.
- Calculate the percentage of detected pixels.
- Display statistical comparison tables.

### 6.9 Threshold Modification Experiment
- Modify HSV threshold values.
- Test narrow and wider green colour ranges.
- Observe changes in segmentation results.
- Analyse the effect of threshold selection and illumination.


## 7. Key Functions Used

| Function | Purpose |
|---|---|
| `cv2.imdecode()` | Decode uploaded image data |
| `cv2.cvtColor()` | Convert between colour spaces |
| `cv2.COLOR_BGR2RGB` | Convert BGR into RGB |
| `cv2.COLOR_RGB2HSV` | Convert RGB into HSV |
| `np.mean()` | Calculate mean channel intensity |
| `np.stack()` | Combine individual channels |
| `np.array_equal()` | Verify image reconstruction |
| `cv2.inRange()` | Perform threshold-based segmentation |
| `cv2.bitwise_and()` | Apply segmentation mask |
| `np.count_nonzero()` | Count detected pixels |
| `plt.imshow()` | Display images |
| `plt.hist()` | Generate histograms |

## 8. Observations

- Individual RGB channels represent the intensity contribution of their respective colours.
- Mean intensity helps understand the average contribution of each channel.
- Combining the extracted channels reconstructs the original image.
- RGB segmentation identifies pixels where green intensity is greater than red and blue intensities.
- HSV segmentation provides more direct control over colour selection through Hue, Saturation and Value thresholds.
- Changing threshold values affects the number of detected pixels.
- Illumination conditions can influence segmentation accuracy.
- HSV is generally more convenient for colour-based segmentation, although its performance depends on the selected thresholds and image conditions.

## 9. Conclusion

In this practical, RGB channel extraction and visualization were implemented using Python and OpenCV.

Individual Red, Green and Blue channels were extracted, displayed and analysed using mean intensity calculations and histograms.

The original images were reconstructed by combining the extracted channels.

Green colour segmentation was performed using both RGB-based channel comparison and HSV-based thresholding. The segmentation results were compared using binary masks, detected pixel counts and percentages.

The practical demonstrates the importance of colour-channel analysis, colour-space conversion and threshold-based segmentation in computer vision applications.

## Repository Structure

```text
CV6/
│
├── README.md
│
├── practical1_YourFullName.ipynb
│
└── practical2_YourFullName.ipynb
```

### How to run

1.  Open the notebook in Google Colab.
2.  Run the notebook cells in order.
3.  When prompted, upload the three instructor-provided images from
    `image-data-set`.
4.  Check that all code cells execute successfully.
5.  Review the generated images, tables, and histograms.
6.  Save the executed notebook with its outputs.
