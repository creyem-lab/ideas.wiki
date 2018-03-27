# Welcome to the ideas wiki!

## Overview of Idea

- 360 degree crime scene annotation
- Capture 360 image
- View image on webpage
- Use AR cards to identify pieces of evidence
- Select AR card
  - Description
  - Linked photos
  - Attachments like report PDFs
  - View attachments in sidebar

## Components

### Web Service Backend
- Python – flask
- Retrieval of case metadata and image
- Get collection of annotations
- Get annotation details
- Adding annotation
- Delete annotation
### Web App Frontend
- Angular
- 1 page
- Image viewer with sidebar for info (just like google maps)
- Look around image and select annotations to view details
- Three.js
### Image Capture
- Need an app to take picture
- When taking a photo of specific evidence with tag, link that automatically to tag in 360 photo
### Image Processing 
- Python opencv
- Identifying AR cards
- Process the AR code to look up the annotation
### Run Environment
- Heroku
### Dev Environment
- Windows with WSL
- Git commit unix line endings
- Use PRs
- 2 Repos, backend and frontend
