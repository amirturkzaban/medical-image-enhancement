# Medical Image Enhancement: Filters & Histogram Equalization

A hands-on, step-by-step tutorial on classical image processing for medical
images. We implement and compare histogram equalization, median, Gaussian, and
Laplacian filters, each with visual examples. The final section tackles a
realistic case, an image with both low contrast and noise, and shows how the
order of operations affects the result (PSNR / SSIM).

## What's inside

1. **Histogram Equalization**: manual numpy implementation vs. OpenCV
2. **Median filter**: removes salt-and-pepper noise
3. **Gaussian filter**: removes Gaussian noise
4. **Laplacian filter**: edge detection and sharpening (and LoG)
5. **Case study**: low contrast + noise, comparing three processing orders
6. **Bonus**: CLAHE

## Key takeaway

Control noise first, then increase contrast, then (optionally) sharpen.
Sharpening before denoising gave the worst result in our experiment.

| Order | PSNR (dB) |
|---|---|
| Denoise -> Equalize | 20.1 |
| Equalize -> Denoise | 19.0 |
| Sharpen -> Equalize -> Denoise | 12.9 |

> The sample image is synthetic (Shepp-Logan phantom + texture), not real
> patient data. Results on real images may differ.

## Run it

```bash
git clone https://github.com/amirturkzaban/medical-image-enhancement.git
cd medical-image-enhancement
pip install -r requirements.txt
jupyter notebook image_processing_medical.ipynb
```

Or open it on Kaggle: <your-kaggle-link>

## Requirements

numpy, opencv-python, scikit-image, matplotlib, jupyter

## Author

Amir Turkzaban ([@amirturkzaban](https://github.com/amirturkzaban))

## License

MIT
