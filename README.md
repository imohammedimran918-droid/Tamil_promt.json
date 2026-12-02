Use JSON Prompting for Tamil Visuals

Project Overview

This project demonstrates how JSON prompting can be used to generate consistent and culturally accurate Tamil-themed visuals. A reusable JSON template is created to control the subject, setting, time of day, lighting, camera, colour palette, style, and aspect ratio.

Objective

To understand how structured JSON prompts help maintain consistency in AI-generated images and videos while changing specific parameters.

Tools Used

- Visual Studio Code
- AI Image Generation Tool
- AI Video Generation Tool
- JSON

Project Structure

Tamil-Visuals-JSON/
│
├── cell1_prompt.json
├── image1_base.png
├── image2_golden_hour.png
├── image3_close_up.png
├── pongal_video.mp4
└── README.md

Implementation

1. Reusable JSON Template

Created a reusable JSON prompt named "cell1_prompt.json" containing structured fields to control image generation.

2. Image Generation

Generated three Tamil-themed images using the same base JSON template.

- Image 1: Original base template.
- Image 2: Changed only the "time_of_day" field to golden hour.
- Image 3: Changed only the "camera.shot" field to close-up.

3. Video Generation

Extended the same JSON template with a motion block to generate a 5-second video.

The motion block includes:

- Subject movement
- Camera movement
- Video duration

Theme

Traditional Pongal celebration in a Tamil Nadu village courtyard, featuring traditional houses, sugarcane, decorated Pongal pots, and Tamil cultural elements.

Learning Outcomes

- Understanding structured JSON prompting.
- Creating reusable AI prompts.
- Controlling image composition through JSON fields.
- Maintaining consistency across multiple AI-generated images.
- Extending image prompts for video generation.

Final Deliverables

- One reusable JSON prompt template.
- Three AI-generated images with controlled variations.
- One 5-second AI-generated video.

Author

AI Developer | AI Prompting Assignment