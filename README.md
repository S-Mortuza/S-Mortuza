# Sayeed Mortuza

I’m a Computer Science and Engineering undergraduate at North South University in Dhaka. I work on computer vision and NLP for Bangla: detecting manipulated media, reading the layout of photographed documents, and tracing generated summaries back to their sources.

Open to internships and graduate roles in applied machine learning and software engineering. [LinkedIn](https://www.linkedin.com/in/sayeed-mortuza-0083b4312/)

## Selected work

### Satyajachai · Multimodal deepfake detection

For our senior design project, a teammate and I retrained two EfficientNet face-swap detectors (B7 and B4) and an NPR image detector. Our team integrated visual and audio analysis into a prototype that flags suspicious segments and explains its findings in Bangla.

[Project code](https://github.com/NSU-CSE499-Research/CSE499-Senior-Design/tree/main/satyajachai) · [Face-analysis implementation](https://github.com/NSU-CSE499-Research/CSE499-Senior-Design/blob/main/satyajachai/engine/faces.py)

### BongoScan AI · Bengali document layout analysis

Our team compared three YOLOv8 configurations on 91 held-out pages under 21 simulated camera conditions. The YOLOv8s model trained on clean images scored **0.555 mAP@0.5 on clean pages** and **0.502 averaged across corruptions**. Training with synthetic noise reduced the relative performance drop, but the clean-trained model still had the highest average score.

[Project and setup](https://github.com/S-Mortuza/BongoScan-AI) · [Experiment results](https://github.com/S-Mortuza/BongoScan-AI/blob/main/results/demo/summary.json) · [Low-light prediction example](https://github.com/S-Mortuza/BongoScan-AI/blob/main/assets/comparisons/low_light_strong.jpg)

### MediBrief-BD · Source-linked patient histories

Our NLP team built a tool that condenses prescriptions and reports into a one-page history for a physician to review. My role covered document processing, fact extraction, and checking each summary claim against the text or image region it came from.

### SouthStack IDE · Collaborative browser editor

I led system design for a team-built IDE that combines real-time editing over WebRTC, Python execution in the browser with Pyodide, and local or cloud AI assistance.

[Repository and architecture](https://github.com/S-Mortuza/SouthStack-IDE)

### Smart Health Guide · Applied machine learning

Completed academic project built with Flask and XGBoost. The app estimates obesity categories from body measurements and lifestyle data, displays class probabilities, and lets users revisit past assessments.

[View the Smart Health Guide repository](https://github.com/S-Mortuza/Smart-Health-Guide)

## Current research

For my undergraduate thesis, *Clearing the Way without V2X*, our three-person team is studying how an ambulance can identify a specific driver in dense traffic and give an unambiguous instruction in Bangla. Our pilot includes 77 videos from 15 areas of Dhaka, with 150 frames annotated in CVAT.

**BD-DriveIntent** is a team project I’ve worked on involving dashcam video from Bangladesh. We’re studying how to identify which road user, such as a pedestrian or rickshaw, might create a risk in the next few seconds.
