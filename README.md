# Unsharp Masking Image Sharpening

A Python implementation of the **Unsharp Masking** image sharpening technique using **OpenCV**, **NumPy**, and **Matplotlib**.

This project demonstrates how image sharpening works by separating an image into its low-frequency and high-frequency components and then enhancing the high-frequency details.

---

## Overview

Unsharp masking is a classic image processing technique used to enhance edges and fine details.

The algorithm follows these steps:

1. Load a grayscale image.
2. Apply a Gaussian blur to create a low-frequency version.
3. Compute the high-frequency mask:
   ```
   Mask = Original Image − Blurred Image
   ```
4. Add a scaled version of the mask back to the original image:
   ```
   Sharpened Image = Original + k × Mask
   ```
5. Display all processing stages.

---

## Features

- Convert image to grayscale
- Apply Gaussian Blur
- Generate the high-frequency mask
- Sharpen the image using unsharp masking
- Display every processing stage using Matplotlib

---

## Technologies Used

- Python 3
- OpenCV
- NumPy
- Matplotlib

---

## Project Structure

```
.
├── redpanda.jpg
├── unsharp_masking.py
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YourUsername/unsharp-masking.git
```

Move into the project directory:

```bash
cd unsharp-masking
```

Install the required libraries:

```bash
pip install opencv-python numpy matplotlib
```

---

## Usage

Run the program:

```bash
python unsharp_masking.py
```

The program will display:

- Original grayscale image
- Gaussian blurred image
- High-frequency mask
- Final sharpened image

---

## Algorithm

### Step 1

Load the image and convert it to grayscale.

### Step 2

Apply Gaussian Blur to remove high-frequency details.

### Step 3

Create the high-frequency mask:

```
Mask = Original − Blurred
```

### Step 4

Sharpen the image:

```
Sharpened = Original + k × Mask
```

where:

- **k** controls the sharpening strength.
- In this project:
  ```
  k = 1.5
  ```

---

## Example Output

The program displays:

- Original Image
- Blurred Image
- High-Frequency Mask
- Sharpened Image

*(Add screenshots here after running the program.)*

---

## Learning Objectives

This project demonstrates:

- Image filtering
- Gaussian blur
- High-pass filtering
- Image sharpening
- NumPy array operations
- OpenCV image processing
- Data visualization with Matplotlib

---

## License

This project is intended for educational purposes.