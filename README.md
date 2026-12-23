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

### How to run

1.  Open the notebook in Google Colab.
2.  Run the notebook cells in order.
3.  When prompted, upload the three instructor-provided images from
    `image-data-set`.
4.  Check that all code cells execute successfully.
5.  Review the generated images, tables, and histograms.
6.  Save the executed notebook with its outputs.

### Repository structure

``` text
CV6/
├── README.md
└── practical1_MillindAmb.ipynb
```

Additional practical notebooks will be added using the naming convention
prescribed by the instructor, for example:

-   `practical2_MillindAmb.ipynb`
-   `practical3_MillindAmb.ipynb`

### Academic integrity

AI tools may be used as learning assistants for understanding concepts,
debugging, and exploring implementations, in accordance with the
instructor's guidelines. The submitted work should be independently
executed and understood. The student must be able to explain the code,
interpret its outputs, and modify the implementation independently.

**AI assistance disclosure:** Update this section, if necessary, to
accurately describe the AI assistance used for this practical.

------------------------------------------------------------------------

*This README describes the Practical 1 work and its intended outputs.
Update the repository contents and completion status after the notebook
has been executed and verified.*
