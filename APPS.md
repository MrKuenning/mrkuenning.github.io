# MrKuenning — Apps, Plugins & Open Source Tools

A complete list of open-source applications, plugins, and archived projects by [@MrKuenning](https://github.com/MrKuenning).

---

## Photo & Media

### Photo & Slide Duplicate Finder
- **GitHub:** https://github.com/MrKuenning/Duplicate-Photo-Finder
- **Releases:** https://github.com/MrKuenning/Duplicate-Photo-Finder/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/Duplicate-Photo-Finder/main/app/assets/app_icon.png
- **Screenshot:** https://github.com/user-attachments/assets/267d3aaf-7dd0-42d7-ac64-859b337d8d41
- **Language:** Python
- **Description:** A local PyQt6 + OpenCLIP desktop app for finding duplicate or visually similar scanned photos and slides, grouping visual events, and batch-writing lossless EXIF dates. Spot duplicates even across different DPIs, crops, rotations, or exposures, rank copies by quality, and safely quarantine rejects.
- **Key Features:**
  - CLIP Visual Similarity Engine with DirectML, CUDA, MPS, or CPU acceleration
  - Objective quality & DPI ranking (Resolution 55%, Sharpness 25%, Exposure 20%)
  - AI Edit & Original pair protection (`_AIEdit` detection)
  - Visual event grouping & lossless EXIF + Windows timestamp writing

### AI Face Tagger
- **GitHub:** https://github.com/MrKuenning/AI-Face-Tagger
- **Releases:** https://github.com/MrKuenning/AI-Face-Tagger/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/AI-Face-Tagger/main/app/icon.png
- **Screenshot:** https://github.com/user-attachments/assets/31c6cd27-03c6-4429-b518-0d3b28a054c4
- **Language:** Python
- **Description:** A PyQt6 desktop app that replicates Picasa-style face detection, clustering, and adaptive people suggestions using local InsightFace models. Tag thousands of family photos offline with GPU/CPU acceleration while writing universal standard face metadata and preserving file timestamps.
- **Key Features:**
  - InsightFace (`buffalo_l`) face detection & clustering
  - NVIDIA CUDA 12/13 (RTX 50-series) & Windows DirectML GPU acceleration
  - Writes universal standard face tag metadata
  - Preserves original file creation and modification timestamps

### Drive Gallery
- **GitHub:** https://github.com/MrKuenning/Drive-Gallery
- **Releases:** https://github.com/MrKuenning/Drive-Gallery/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/Drive-Gallery/main/DRIVE_ROOT/%5BGallery%20Data%5D/assets/icon.png
- **Screenshot:** https://github.com/user-attachments/assets/a1be805d-17db-442e-aff9-bc7ba6894710
- **Language:** Python
- **Description:** A standalone, portable photo and home video gallery generator designed specifically for thumb drives and external hard drives. Works instantly on Windows, macOS, and Linux with zero installation and 100% offline privacy.
- **Key Features:**
  - Zero-installation portable gallery for USB & external drives
  - Cross-platform support (Windows, macOS, Linux)
  - 100% offline privacy with local media playback
  - Fast thumbnail generation and folder browsing

### Auto Photo Tagger
- **GitHub:** https://github.com/MrKuenning/Auto-Photo-Tagger
- **Releases:** https://github.com/MrKuenning/Auto-Photo-Tagger/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/Auto-Photo-Tagger/main/assets/app_icon.png
- **Screenshot:** https://github.com/user-attachments/assets/80cd06b2-abbc-46ba-b7d1-6da51ffb4a5f
- **Language:** Python
- **Description:** An AI-powered desktop app for intelligent image analysis, booru-style tag classification, and safe metadata embedding using ONNX Runtime. Automatically organize and standardize large image libraries locally with modern vision models without cloud uploads.
- **Key Features:**
  - Supports WD SwinV2, ConvNeXt, and ViT ONNX vision models
  - Tag vocabulary standardization and threshold tuning
  - Safe metadata embedding directly into image files
  - Batch processing for large local photo collections

### Face Tag Fixer
- **GitHub:** https://github.com/MrKuenning/Face-Tag-Fixer
- **Releases:** https://github.com/MrKuenning/Face-Tag-Fixer/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/Face-Tag-Fixer/main/assets/app_icon.png
- **Screenshot:** None
- **Language:** Python
- **Description:** A PyQt6 desktop utility for viewing, editing, syncing, and stripping Picasa (`XMP-mwg-rs`) and Standard/Windows (`XMP-MP`) face tags. Bridge compatibility gaps between legacy Picasa face tags and modern photo managers while automatically preserving the oldest file dates.
- **Key Features:**
  - View, edit, sync, and strip `XMP-mwg-rs` and `XMP-MP` face tags
  - Convert legacy Picasa tags to standard Windows/WLPG format
  - Automatic oldest-date preservation on modified files
  - Clean PyQt6 batch inspection interface

### Photo Date Changer
- **GitHub:** https://github.com/MrKuenning/Photo-Date-Changer
- **Releases:** https://github.com/MrKuenning/Photo-Date-Changer/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/Photo-Date-Changer/main/assets/icon.png
- **Screenshot:** None
- **Language:** Python
- **Description:** A fast PyQt6 desktop tool for setting dates on old scanned photos—individually or in batches—by decade, year, month, or exact day. Makes organizing digitized family photo archives effortless when you only know an approximate era or year.
- **Key Features:**
  - Flexible date precision: decade, year, month, or exact day
  - Single-photo or batch date assignment
  - Updates EXIF and filesystem timestamps cleanly
  - Lightweight PyQt6 interface built for scanned archives

### ScanSlicer
- **GitHub:** https://github.com/MrKuenning/ScanSlicer
- **Releases:** https://github.com/MrKuenning/ScanSlicer/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/ScanSlicer/main/assets/icon.png
- **Screenshot:** https://github.com/user-attachments/assets/094fc566-1f74-4bc6-87d9-cc0a24a2937e
- **Language:** Python
- **Description:** Automatically detects and slices individual photographs from a multi-photo flatbed scanner bed scan. Save hours of manual cropping when digitizing stacks of physical prints—scan 3–5 photos at once and split them cleanly.
- **Key Features:**
  - Automatic multi-photo boundary detection on scanner beds
  - Cleanly crops and exports individual photos
  - Batch processing for high-volume print digitization
  - Simple, fast desktop workflow

---

## AI & Creative

### AI Photo Frame 2
- **GitHub:** https://github.com/MrKuenning/AI-Photo-Frame-2
- **Releases:** https://github.com/MrKuenning/AI-Photo-Frame-2/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/703f98bf-126a-4840-9604-c0231d6a9954
- **Language:** Python / React
- **Description:** A modern web-based photo and video frame rebuilt with React + Vite and a FastAPI + SQLite backend for real-time folder monitoring. Turn a second monitor into a live, auto-refreshing gallery for your AI-generated images and videos with smart NSFW filtering.
- **Key Features:**
  - React + Vite frontend with sleek glassmorphism UI
  - FastAPI + SQLite backend for instant indexing
  - Real-time folder watching for new images and videos
  - Smart NSFW filtering and responsive navigation

### Lora Model Manager 2
- **GitHub:** https://github.com/MrKuenning/Lora-Model-Manager-2
- **Releases:** https://github.com/MrKuenning/Lora-Model-Manager-2/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/434732d1-12c4-4dfc-a2dc-5bb15ca6ccbc
- **Language:** Vue
- **Description:** A Vue-rebuilt web application for organizing, renaming, and managing thousands of AI LoRA and Checkpoint models with Civitai metadata. Keep massive local Stable Diffusion / AI model libraries tidy with visual thumbnails, trigger words, and fast search.
- **Key Features:**
  - Rebuilt in Vue for fast, responsive browsing of thousands of models
  - Civitai metadata & thumbnail syncing
  - Easy renaming, tagging, and folder organization
  - Quick access to trigger words and model notes

### STL Painter
- **GitHub:** https://github.com/MrKuenning/STL-Painter
- **Releases:** https://github.com/MrKuenning/STL-Painter/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/STL-Painter/main/public/logo-256.png
- **Screenshot:** https://github.com/user-attachments/assets/d21eaf50-c02c-4cd1-be56-b7987bf6dfb8
- **Language:** JavaScript
- **Description:** A browser-based, client-side tool to project 2D images, logos, and graphics directly onto 3D STL meshes and export multi-color `.3MF` files. Prepare multi-color 3D prints for Bambu Studio and Bambu Lab printers right in your browser with no installation required.
- **Key Features:**
  - 100% client-side 3D STL mesh painting in the browser
  - Project 2D images, logos, and graphics onto 3D surfaces
  - Exports native multi-color `.3MF` files
  - Ready for Bambu Studio & Bambu Lab printers

---

## Utilities & Automation

### OrchestratorUI
- **GitHub:** https://github.com/MrKuenning/OrchestratorUI
- **Releases:** https://github.com/MrKuenning/OrchestratorUI/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/44705f45-895c-40a5-8cf3-f92da617bd54
- **Language:** JavaScript
- **Description:** A web-based process manager and orchestrator to launch, monitor, and control local scripts, workers, and web UIs from one dashboard. Replace a messy sea of open terminal windows with a single unified control panel and centralized log viewer.
- **Key Features:**
  - Unified web dashboard for local scripts, workers, and web UIs
  - Start, stop, restart, and monitor process status
  - Centralized live log streaming
  - Remote-friendly management from any browser

### PPT Song Embed
- **GitHub:** https://github.com/MrKuenning/PPT-Song-Embed
- **Releases:** https://github.com/MrKuenning/PPT-Song-Embed/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/547db27e-2473-4d5f-9acc-7d21adc2087b
- **Language:** Python
- **Description:** A Windows utility that selects songs from The Paperless Hymnal, picks specific verses, and embeds them into a master PowerPoint. Build Sunday service slideshows in seconds—and even inject on-the-fly songs into an active presentation.
- **Key Features:**
  - Integrates seamlessly with The Paperless Hymnal
  - Scan slide structures and select specific verses
  - Embeds slides directly into a master PowerPoint
  - Supports on-the-fly song injection into active presentations

### VISCA Camera Person Tracking
- **GitHub:** https://github.com/MrKuenning/VISCA-Camera-Person-Tracking
- **Releases:** https://github.com/MrKuenning/VISCA-Camera-Person-Tracking/releases
- **Logo:** https://raw.githubusercontent.com/mrkuenning/VISCA-Camera-Person-Tracking/main/assets/app_icon.png
- **Screenshot:** https://github.com/user-attachments/assets/2983b2e5-8b4c-4a66-87da-92c774f52141
- **Language:** Python
- **Description:** A PyQt6 desktop app for smooth, automated speaker framing on VISCA-over-IP PTZ cameras (like Sony SRG-300SE) over RTSP. Automate camera pan/tilt/zoom tracking for live streams, churches, and presentations without a dedicated camera operator.
- **Key Features:**
  - Automated speaker detection & smooth PTZ framing
  - VISCA-over-IP control for Sony PTZ cameras
  - Live RTSP video preview with tracking overlays
  - Manual PTZ override and preset controls

---

## Plugins

### Wan2GP HideUI
- **GitHub:** https://github.com/MrKuenning/Wan2GP-HideUI
- **Releases:** https://github.com/MrKuenning/Wan2GP-HideUI/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/31014e63-4421-4a67-8f9f-cd99f5311ffa
- **Language:** Python
- **Description:** A plugin for WAN2GP that adds a floating menu to toggle UI element visibility, presets, and compact mode. Declutter your WAN2GP workspace with Normal and Edit modes so you can focus on the controls you actually use.
- **Key Features:**
  - Floating menu to toggle individual WAN2GP UI elements
  - Normal Mode for everyday use & Edit Mode for customization
  - Multi-preset system & multi-target resolution support
  - Compact Mode for smaller screens

### SD-WebUI Reactor RTX 50
- **GitHub:** https://github.com/MrKuenning/sd-webui-reactor-RTX50
- **Releases:** https://github.com/MrKuenning/sd-webui-reactor-RTX50/releases
- **Logo:** None
- **Screenshot:** None
- **Language:** Python
- **Description:** A compatibility fork/plugin of SD-WebUI Reactor updated with NVIDIA RTX 50-series (Blackwell) GPU support. Run Reactor face-swapping workflows smoothly on newer RTX 50-series hardware without CUDA compatibility errors.
- **Key Features:**
  - Adds NVIDIA RTX 50-series (Blackwell) support
  - Drop-in plugin for Stable Diffusion WebUI
  - Maintains full Reactor face-swapping functionality

---

## Archived (Replaced by v2)

### AI Photo Frame (v1)
- **GitHub:** https://github.com/MrKuenning/AI-Photo-Frame
- **Releases:** https://github.com/MrKuenning/AI-Photo-Frame/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/d3fff599-33b1-4330-94cd-2ef67f87129f
- **Language:** JavaScript
- **Description:** The original lightweight, glassmorphism web photo/video frame that watches a folder and updates in real time. Replaced by **AI Photo Frame 2**.
- **Key Features:**
  - Lightweight glassmorphism web UI
  - Real-time folder monitoring for new images and videos
  - Superseded by AI Photo Frame 2

### Lora Model Manager (v1)
- **GitHub:** https://github.com/MrKuenning/Lora-Model-Manager
- **Releases:** https://github.com/MrKuenning/Lora-Model-Manager/releases
- **Logo:** None
- **Screenshot:** https://github.com/user-attachments/assets/434732d1-12c4-4dfc-a2dc-5bb15ca6ccbc
- **Language:** JavaScript
- **Description:** Original web-based manager for organizing collections of LoRA and Checkpoint models, thumbnails, and Civitai metadata. Replaced by **Lora Model Manager 2**.
- **Key Features:**
  - Organize LoRA and Checkpoint models with thumbnails
  - Civitai metadata syncing
  - Superseded by Lora Model Manager 2
