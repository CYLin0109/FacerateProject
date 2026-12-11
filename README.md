# Face Detection: How Far Are We from Beauty?

This project uses facial landmarks to measure the proportions of a person's features and compare them with two aesthetic standards, the golden ratio and the "three sections, five eyes" rule. Each test photo is then matched against a celebrity face database to find the most similar celebrity, and cluster analysis is used to explore how facial features differ between groups.

**Team:** Pei-Yu Lai, Ching-Ju Kung, Cheng-Yi Lin, Jou-Chi Chen

---

## Contents

- [Background](#background)
- [Aesthetic Standards](#aesthetic-standards)
- [Pipeline](#pipeline)
- [Implementation](#implementation)
- [Findings](#findings)
- [Future Work](#future-work)
- [Tech Stack](#tech-stack)

---

## Background

People usually find a face attractive because of how the facial features and the face shape work together. Beauty standards shift over time and beauty itself is hard to quantify, but the proportions that people find pleasing still follow recognisable patterns.

We built a face-recognition module to study these "golden" proportions. We ran statistical analysis on the extracted measurements in SPSS and matched each test face with the celebrity it most resembles.

## Aesthetic Standards

### Golden Ratio

Oval and V-shaped faces are widely considered the most attractive face shapes. By the classic aesthetic guideline, an ideal face has a length-to-width ratio of about **1.618 : 1**, which is the golden ratio.

### Three Sections (vertical proportions)

The face's length is split into three equal parts, each taking up 1/3:

| Section | Range |
|---------|-------|
| Upper   | Hairline → brow ridge |
| Middle  | Brow ridge → base of the nose |
| Lower   | Base of the nose → chin |

### Five Eyes (horizontal proportions)

The face's width, measured from the left hairline to the right hairline, equals five eye-widths. The gap between the eyes is one eye-width, and so is the distance from each outer eye corner to the hairline, so each segment takes up 1/5.

## Pipeline

```
Face detection → Face recognition → Facial landmark extraction (Dlib)
                                              │
            ┌───────┬────────┬────────┬───────┴─┬────────┐
         Left eye  Right eye  Eyebrows  Nose bridge  Mouth   (5 indicators)
                                              │
            ┌─────────────────────────────────┴──────────────────────────┐
 Celebrity photos → database (mean of each indicator)    Test photo → indicator values
            └─────────────────────────────────┬──────────────────────────┘
                                     Compare values
                                              │
                              Find the closest celebrity
```

1. **Face detection:** find where the face is in the photo.
2. **Feature extraction:** mark facial landmarks with Dlib and calculate five ratio indicators (left eye, right eye, eyebrows, nose bridge, mouth).
3. **Database:** average each indicator across the celebrity photos to build a reference database.
4. **Matching:** calculate the same indicators for the test photo and find the celebrity with the closest values.

## Implementation

### Basic

- Detect faces and mark facial landmarks.
- Calculate facial proportions based on the golden ratio and the "three sections, five eyes" rule.
- Output the ratio values for each photo.

### Advanced (Demo)

- Take a test photo and calculate its facial indicators.
- Compare them with the celebrity database and show the closest match.

## Findings

We ran separate cluster analyses for the female and male samples in SPSS.

### Female

- **Eye spacing** is the main difference between Cluster 1 and Cluster 2. The ideal is a gap between the eyes roughly equal to one eye-width.
- The two women in Cluster 2 (W2, W7) have relatively small eyes for their face, yet both are still considered very attractive.
- In both clusters, the **face-width-to-eyebrow ratio** is tightly grouped, which suggests that well-shaped eyebrows bring a face closer to the ideal proportions.

### Male

- **Eye spacing** is again the main difference between the clusters, and nose-bridge proportions also differ slightly.
- Cluster 1 (E5, W6) has relatively small eyes and usually a longer nose bridge, which gives a deep-set look.
- Men with smaller eyes can emphasise nose contouring. With masks during the pandemic, the upper half of the face is what people see!

## Future Work

- Automatically select front-facing photos from a large photo set.
- Add skin-texture detection and track how facial features change over time.
- Use a larger dataset to make the results more precise.
- Apply the tool in aesthetic clinics, eyebrow studios, or as guidance for makeup artists, to bring people one step closer to the golden ratio.

## Tech Stack

| Purpose | Tool |
|---------|------|
| Facial landmark detection | Dlib |
| Statistics and cluster analysis | SPSS |
