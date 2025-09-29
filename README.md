# Rental vs Purchase Decision Agent

AI agent system to help users decide between renting and purchasing housing using AWS Bedrock and Streamlit.

## Features

- Multi-agent analysis system with rental and purchase perspectives
- AWS Bedrock integration with Claude 3 Sonnet
- Interactive Streamlit web interface
- 6-axis radar chart visualization
- Personalized recommendations based on user input

## Setup

1. Copy `.env.example` to `.env` and configure your AWS credentials
2. Install dependencies: `uv sync`
3. Run the application: `streamlit run ui/main.py`

## Requirements

- Python 3.10+
- AWS account with Bedrock access
- UV package manager

## Architecture

The system consists of three main components:
- **Rental Analysis Agent**: Analyzes benefits of renting
- **Purchase Analysis Agent**: Analyzes benefits of purchasing
- **Decision Agent**: Makes final recommendation based on both analyses