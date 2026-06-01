# GPT Fine-Tuning with OpenAI API

This project provides a complete workflow for fine-tuning an OpenAI model (like GPT-3.5-Turbo) using custom datasets stored on Google Drive. It is designed to be run in Google Colab.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Workflow](#workflow)
- [Usage](#usage)

## Prerequisites
- An OpenAI API Key.
- Training and Validation datasets in `.jsonl` format.
- Google Drive storage for your datasets.

## Installation

```bash
pip install openai
```

## Project Structure
- **Setup**: Configures the OpenAI client and mounts Google Drive.
- **Data Upload**: Sends `.jsonl` files to OpenAI's servers.
- **Fine-Tuning**: Initiates a fine-tuning job with specific hyperparameters.
- **Monitoring**: Streams real-time events and polls for completion status.
- **Inference**: Compares the base model's performance against the new fine-tuned model.

## Workflow

1. **Environment Setup**: Authentication with OpenAI and mounting Drive.
2. **File Preparation**: Pointing to the training and validation files in `/content/drive`.
3. **Uploading**: Using `client.files.create` to register datasets.
4. **Job Creation**: Starting the fine-tuning job using `client.fine_tuning.jobs.create`.
5. **Tracking**: Monitoring progress via events and status checks.
6. **Retrieval**: Getting the final `fine_tuned_model` ID.

## Usage
Once the job is `succeeded`, you can call your model as follows:

```python
answer = client.chat.completions.create(
    model=fine_tuned_model,
    messages=[{"role": "user", "content": "Your Prompt Here"}]
)
print(answer.choices[0].message)
```