# 🌳 Tree Segmentation on Drone Orthophotos (OTB + Python)

This project demonstrates an automated workflow for detecting and segmenting individual trees from high‑resolution drone orthophotos using **Orfeo Toolbox (OTB)** and **Python**.  
It is designed as a reproducible, scalable, and modular pipeline suitable for forestry, environmental monitoring, and precision agriculture.

---

## 🎯 Objectives

- Perform radiometric and geometric preprocessing of drone imagery  
- Apply object‑based segmentation using OTB (Large‑Scale MeanShift)  
- Extract tree crowns and canopy metrics  
- Produce vector outputs ready for GIS integration  
- Provide a reproducible workflow for large‑scale processing  

---

## 🛰️ Workflow Overview

1. **Preprocessing**
   - Orthophoto normalization  
   - Noise reduction  
   - Optional DSM/DTM integration  

2. **Segmentation (OTB)**
   - Large‑Scale MeanShift  
   - Region merging  
   - Object filtering  

3. **Post‑processing**
   - Morphological operations  
   - Tree crown extraction  
   - Conversion to polygons  

4. **Export & Visualization**
   - GeoPackage / Shapefile  
   - QGIS visualization  
   - Metrics extraction (height, crown area, density)  

---

## 🧰 Technologies Used

- **Orfeo Toolbox (OTB)**
- **Python** (Rasterio, NumPy, scikit-image, geopandas)
- **GDAL**
- **QGIS**
- **Optional:** PDAL, CloudCompare

---

## 📁 Repository Structure

