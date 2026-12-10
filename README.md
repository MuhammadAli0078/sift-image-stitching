# SIFT image stitching

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MuhammadAli0078/sift-image-stitching/blob/main/sift_image_stitching.ipynb)

Joins two overlapping photos into one panorama with OpenCV. The notebook finds SIFT features in both photos, matches them, estimates a homography with RANSAC and blends the result. It also tries Harris corners and HOG features on the first photo.

![Stitched panorama](images/panorama.png)

## Steps

1. Detect Harris corners in the first photo.
2. Find SIFT keypoints in both photos and compute a 128-value descriptor for each one.
3. Match descriptors by brute force and keep the pairs that pass Lowe's ratio test at 0.75.
4. Estimate the homography with RANSAC, allowing 5 pixels of reprojection error.
5. Warp the first photo into the second one's coordinates and average the pixels where they overlap.
6. Compute HOG features with two settings and compare their sizes.

![Matches kept by RANSAC](images/ransac_inliers.png)

## Numbers from this run

| Measurement | Value |
|---|---|
| SIFT keypoints, photo 1 | 2,327 |
| SIFT keypoints, photo 2 | 2,102 |
| Matches after the ratio test | 1,335 |
| RANSAC inliers | 1,321 (99.0%) |
| HOG length, 9 orientations and 8 x 8 cells | 216,144 |
| HOG length, 12 orientations and 16 x 16 cells | 69,264 |

The homography is close to a plain shift of 396 pixels across and 4 down, so almost every match agrees with it. Photos taken from different angles would give a lower inlier ratio.

## Run it

Upload two overlapping photos to Colab as `img1.png` and `img2.png`. To run it locally, change the two paths in the second code cell and then:

```bash
pip install -r requirements.txt
jupyter notebook sift_image_stitching.ipynb
```

## Limits

The overlap is a 50/50 average with no exposure correction, so anything that moves between the two photos will look doubled.
