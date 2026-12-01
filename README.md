# PRODIGY_GA_02
Text-to-image generation using a pretrained Stable Diffusion model
# PRODIGY_GA_02 – Image Generation with Pre-trained Models

## Project Overview

This project implements a text-to-image generation system using a pretrained Stable Diffusion model. It generates images based on natural language prompts and demonstrates how prompt engineering and generation parameters influence the output.

The project was developed as **Task-02** for the Generative AI Internship at Prodigy Infotech.

## Objective

To utilize a pretrained generative model to create images from text prompts and understand the fundamentals of diffusion-based image generation.

## Technologies Used

- Python
- Google Colab
- PyTorch
- Hugging Face Diffusers
- Stable Diffusion 1.5
- Gradio
- Matplotlib

## Features

- Text-to-image generation using natural language prompts
- Pretrained Stable Diffusion model
- GPU-based image generation
- Negative prompts to reduce unwanted image features
- Adjustable inference steps and guidance scale
- Image saving and downloading
- Interactive Gradio web interface

## Model

The project uses the pretrained Stable Diffusion 1.5 model:

`stable-diffusion-v1-5/stable-diffusion-v1-5`

The model generates images by progressively denoising random noise while using the text prompt as guidance.

## Implementation

The project was implemented in Google Colab using a Tesla T4 GPU.

The main workflow includes:

1. Installing the required Python libraries.
2. Loading the pretrained Stable Diffusion model.
3. Generating images from text prompts.
4. Experimenting with different prompts.
5. Saving the generated images.
6. Creating an interactive interface using Gradio.

## Example Prompt

A beautiful futuristic city at sunset, glass skyscrapers, flying cars, cinematic lighting, highly detailed digital art.

## How to Run

1. Open the project notebook in Google Colab.
2. Select a GPU runtime.
3. Run the notebook cells in order.
4. Load the pretrained model.
5. Enter a text prompt.
6. Generate and save the image.
7. Launch the Gradio interface to generate images interactively.

## Project Structure

```text
PRODIGY_GA_02/
│
├── PRODIGY_GA_02_Image_Generation.ipynb
├── generated_images/
│   ├── puppy_garden.png
│   ├── cyberpunk_city.png
│   └── mountain_village.png
└── README.md
```

## Learning Outcomes

- Understanding pretrained generative models
- Learning the basic workflow of diffusion models
- Exploring prompt engineering
- Understanding inference steps and guidance scale
- Using GPU acceleration for image generation
- Building an interactive AI application using Gradio

## Internship Task

**Organization:** Prodigy Infotech  
**Track:** Generative AI  
**Task:** Task-02 – Image Generation with Pre-trained Models

