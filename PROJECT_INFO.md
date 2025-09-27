# AutomateJobs - Configuration Guide

## Project Details
- **Project Name**: AutomateJobs
- **Version**: 1.0.0
- **Purpose**: LinkedIn Job Application Automation Tool

## Configuration Requirements
This project needs to be customized with your personal information before use:

### Personal Details (config/personals.py)
- **Name**: Update with your full name
- **Location**: Set your current city and state
- **Phone**: Add your contact number
- **Address**: Complete address information

### Job Search Configuration (config/search.py)
- **Target Roles**: Customize job titles you're searching for
- **Location Preference**: Set preferred work locations
- **Experience Level**: Configure based on your experience
- **Job Type**: Set job type preferences (Full-time, Part-time, etc.)

### Account Configuration (config/secrets.py)
- **LinkedIn Credentials**: Add your LinkedIn login details
- **AI API Keys**: Configure OpenAI, Gemini, or DeepSeek API keys

### Resume & Experience (config/questions.py)
- **Resume Path**: Point to your resume file
- **Years of Experience**: Set your experience level
- **Professional Summary**: Add your LinkedIn summary
- **Previous Employer**: Add your recent company details

### AI Integration
- **Provider**: Choose between OpenAI, Gemini, or DeepSeek
- **Model**: Select appropriate model for your provider
- **Purpose**: Intelligent question answering and skill extraction

## Setup Checklist
⚠️ **REQUIRED BEFORE FIRST RUN:**

□ Personal information configured (config/personals.py)
□ Job search preferences set (config/search.py)
□ LinkedIn credentials added (config/secrets.py)
□ Resume path configured (config/questions.py)
□ AI provider configured (config/secrets.py)

## Usage
1. Complete all configuration files with your details
2. Run `python runAiBot.py` to start the automated job application process
3. For UI dashboard, run `python app.py` and visit http://localhost:5000

## Security Note
⚠️ **Important**: Never commit your personal details, API keys, or passwords to version control. Keep your configuration files private.
