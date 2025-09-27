# AutomateJobs - Setup Instructions

## Quick Start Guide

### 1. Initial Setup
```bash
# Clone the repository
git clone [your-repo-url]
cd AutomateJobs_NEW

# Install dependencies
pip install -r requirements.txt
```

### 2. Configuration Files Setup
The project includes example configuration files that you need to copy and customize:

```bash
# Copy example files to create your configuration
cp config/personals.example.py config/personals.py
cp config/secrets.example.py config/secrets.py
```

### 3. Configure Your Personal Information

#### A. Personal Details (`config/personals.py`)
```python
# Update with your information
first_name = "Your_First_Name"
last_name = "Your_Last_Name"
phone_number = "+1 1234567890"
current_city = "Your City, State"
street = "Your Street Address"
state = "Your State"
zipcode = "Your Zipcode"
```

#### B. LinkedIn Credentials (`config/secrets.py`)
```python
# Your LinkedIn login
username = "your_linkedin_email@example.com"
password = "your_password"

# AI API Configuration
llm_api_key = "your_openai_api_key_here"  # Get from https://platform.openai.com/api-keys
```

#### C. Resume and Experience (`config/questions.py`)
```python
# Update these values
default_resume_path = "config/Your_Resume.pdf"  # Path to your resume
years_of_experience = "2"  # Your years of experience
linkedin_headline = "Your Professional Headline"
recent_employer = "Your Previous Company"
```

#### D. Job Search Preferences (`config/search.py`)
```python
# Customize job search terms
search_terms = ["Software Engineer", "Full Stack Developer", "Your Target Role"]
search_location = "Your Preferred Location"  # or "" for no location filter
current_experience = 2  # Your years of experience
```

### 4. Add Your Resume
Place your resume file in the `config/` folder and update the path in `config/questions.py`:
```python
default_resume_path = "config/Your_Resume.pdf"
```

### 5. Test Configuration
Run the validator to check your configuration:
```bash
python -c "from modules.validator import validate_config; validate_config()"
```

### 6. Run the Application
```bash
# Start the job application bot
python runAiBot.py

# Or run the web dashboard
python app.py
# Then visit http://localhost:5000
```

## Security Notes

⚠️ **IMPORTANT SECURITY REMINDERS:**

1. **Never commit your personal files:**
   - `config/personals.py`
   - `config/secrets.py`
   - Resume files (*.pdf, *.docx)

2. **Keep your API keys secure:**
   - Don't share your `secrets.py` file
   - Use environment variables for production
   - Regenerate API keys if compromised

3. **The `.gitignore` file is configured to protect:**
   - Personal configuration files
   - Resume files
   - Application logs
   - Generated data

## Configuration Examples

### For Software Engineers:
```python
# config/search.py
search_terms = ["Software Engineer", "Full Stack Developer", "Backend Developer", "Frontend Developer"]
experience_level = ["Entry level", "Associate", "Mid-Senior level"]
```

### For Data Scientists:
```python
# config/search.py
search_terms = ["Data Scientist", "Machine Learning Engineer", "Data Analyst", "AI Engineer"]
experience_level = ["Entry level", "Associate", "Mid-Senior level"]
```

### For DevOps Engineers:
```python
# config/search.py
search_terms = ["DevOps Engineer", "Site Reliability Engineer", "Cloud Engineer", "Infrastructure Engineer"]
experience_level = ["Associate", "Mid-Senior level"]
```

## Troubleshooting

### Common Issues:

1. **Configuration Error:**
   - Ensure all required fields in config files are filled
   - Check for typos in variable names
   - Validate string quotes and formatting

2. **LinkedIn Login Issues:**
   - Verify credentials in `config/secrets.py`
   - Enable 2FA and use app-specific password if needed
   - Clear browser cache and cookies

3. **AI API Errors:**
   - Verify API key is valid and has credits
   - Check API provider settings
   - Ensure correct model names

4. **Resume Upload Issues:**
   - Verify file path is correct
   - Ensure file exists and is readable
   - Use PDF format for best compatibility

## Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review error logs in the `logs/` folder
3. Verify all configuration files are properly set up
4. Create an issue in the GitHub repository

## Next Steps

Once configured:
1. Start with a small number of applications to test
2. Monitor the application logs
3. Adjust search terms and filters based on results
4. Use the web dashboard to track applied jobs

Good luck with your job search! 🚀
