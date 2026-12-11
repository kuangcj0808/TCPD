# TCPD

Official repository for **Tracklet-Conditioned Prototype Diffusion for Video-Based Visible-Infrared Person Re-Identification**.

🎉 Accepted at **AAAI 2027**.

## Code Coming Soon

The code is being prepared for release and will be publicly available soon. Stay tuned!

## Overview

TCPD is a framework for video-based visible-infrared person re-identification that learns modality-robust tracklet representations through conditional prototype recovery.

- **Tracklet Representation Aggregation (TRA)** integrates global temporal information with local body-part appearance and structural relations.
- **Conditional Diffusion Recovery (CDR)** uses each visible or infrared tracklet as a condition to recover a shared identity prototype, providing auxiliary supervision during training.

During inference, CDR and the prototype bank are discarded, and the learned tracklet representations are directly used for retrieval.
