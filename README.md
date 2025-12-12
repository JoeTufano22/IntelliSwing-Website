# IntelliSwing - AI-Powered Golf Swing Analysis

A Computer Vision project for analyzing golf swings using temporal event detection and spatial skeletal alignment.

## Project Overview

IntelliSwing uses deep learning and computer vision techniques to analyze golf swings through two complementary models:
- **Temporal Model**: EventDetector with MobileNetV2 + LSTM for detecting swing events
- **Spatial Model**: SkeletonAutoencoder for pose quality assessment

## Website

This repository contains the project website. To deploy to GitHub Pages:

1. Push this repository to GitHub
2. Go to Settings → Pages
3. Select the source branch (main/master) and folder (root)
4. Your site will be available at `https://yourusername.github.io/IntelliSwing-Website/`

## Local Development

Simply open `index.html` in a web browser to view the site locally.

## Repository Structure

```
.
├── index.html          # Main website file
├── media/              # Images and media assets
└── README.md          # This file
```

