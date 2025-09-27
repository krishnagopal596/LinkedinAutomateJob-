# AutomateJobs - Personal LinkedIn Job Application Bot 🤖
This is a **personal project** - a web scraping bot that automates the process of job applications on LinkedIn for individual use. It searches for jobs relevant to you, answers all questions in application form, customizes your resume based on the collected job information, such as skills required, description, about company, etc. and applies to the job. Can apply 100+ jobs in less than 1 hour.

**⚠️ PERSONAL USE ONLY - This project is designed for individual job seekers and is not intended for commercial use or redistribution.** 


## 📽️ About This Personal Project
This is a **personal automation tool** developed for individual job search purposes. It includes:

- **Personal Configuration**: Customized with your own job search preferences
- **Individual Use**: Designed for single-user personal job applications
- **Private Setup**: All personal data and credentials remain on your local machine
- **AI Integration**: Optional AI assistance for intelligent question answering
- **Customizable Targeting**: Set your preferred locations, experience levels, and job types

### 🔒 Privacy & Personal Use
- All personal information stays on your local machine
- No data sharing or external services (except chosen AI providers)
- Designed for individual job seekers, not commercial use
- Your LinkedIn credentials and resume data remain private


## ✨ Content
- [Introduction](#automatejobs---personal-linkedin-job-application-bot-)
- [About This Personal Project](#%EF%B8%8F-about-this-personal-project)
- [Index](#-content)
- [Install](#%EF%B8%8F-how-to-install)
- [Configure](#-how-to-configure)
- [Contributor Guidelines](#-contributor-guidelines)
- [Features](#-feature-list)
- [My letter for YOU ❤️](#%EF%B8%8F-my-heartfelt-letter-to-you-%EF%B8%8F)
- [Updates](%EF%B8%8F-major-updates-history)
- [Disclaimer](#-disclaimer)
- [Terms and Conditions](#%EF%B8%8F-terms-and-conditions)
- [License](#%EF%B8%8F-license)
- [Socials](#-socials)
- [Support and Discussions](#-community-support-and-discussions)

<br>

## ⚙️ Personal Installation Guide
**This is for personal use only. Follow these steps to set up your own instance:**

1. **Python Setup**: Install [Python 3.10](https://www.python.org/) or above. Visit https://www.python.org/downloads/ to download and install Python. **Ensure Python is added to your system PATH**.

2. **Install Dependencies**: Open a terminal/command prompt and install required packages:
  ```bash
  pip install -r requirements.txt
  ```
  Or manually install core packages:
  ```bash
  pip install undetected-chromedriver pyautogui setuptools openai flask-cors flask
  ```

3. **Chrome Browser**: Download and install the latest version of [Google Chrome](https://www.google.com/chrome) in its default location.

4. **Get the Code**: Clone this repository or download as ZIP file for your personal use.

5. **Chrome Driver** (Optional): If you set `stealth_mode = False` in `config/settings.py`, download the appropriate [Chrome Driver](https://googlechromelabs.github.io/chrome-for-testing/) for your Chrome version.
   - **Windows users**: Run `windows-setup.bat` in the `/setup` folder to auto-install ChromeDriver.

6. **Personal Configuration**: This is the most important step - you'll need to configure all your personal information (see Configuration section below).

**⚠️ Important**: This tool is for your personal job search only. Do not share your configured version or use it for others.

[back to index](#-content)

<br>

## 🔧 Personal Configuration Guide
**Configure this tool with YOUR personal information for YOUR job search:**

### Step 1: Personal Information
1. **Copy example files**: 
   ```bash
   cp config/personals.example.py config/personals.py
   cp config/secrets.example.py config/secrets.py
   ```

2. **Configure `config/personals.py`**: Enter YOUR personal details:
   - Your name, phone number, address
   - Your current city and location preferences
   - Your demographic information (optional)

### Step 2: Job Search Preferences
3. **Configure `config/search.py`**: Set YOUR job search criteria:
   - Job titles you're looking for
   - Preferred locations
   - Experience level and salary expectations
   - Companies to target or avoid

### Step 3: Account & AI Setup
4. **Configure `config/secrets.py`**: Add YOUR credentials:
   - Your LinkedIn username and password
   - Your OpenAI/Gemini/DeepSeek API key (optional but recommended)
   - **⚠️ NEVER share this file - it contains your private credentials**

### Step 4: Resume & Experience
5. **Configure `config/questions.py`**: Set YOUR professional details:
   - Path to YOUR resume file
   - Your years of experience
   - Your professional headline and summary
   - Your previous employer information

### Step 5: Application Settings
6. **Configure `config/settings.py`**: Adjust behavior settings:
   - Application speed and intervals
   - Stealth mode settings
   - Pause options for manual review

### Step 6: Add Your Resume
7. **Add YOUR resume**: Place your resume file in the `config/` folder and update the path in `config/questions.py`

### Step 7: Run Your Personal Bot
8. **Start applying**: Run `python runAiBot.py` to begin YOUR job search
9. **Track applications**: Run `python app.py` and visit `http://localhost:5000` to see YOUR application history

**🔒 Privacy Note**: All your personal information stays on YOUR computer. This is YOUR personal tool.

[back to index](#-content)

<br>


## 🧑‍💻 Contributor Guidelines
Thank you for your efforts and being a part of the community. All contributions are appreciated no matter how small or big. Once you contribute to the code base, your work will be remembered forever.

NOTE: Only Pull request to `community-version` branch will be accepted. Any other requests will be declined by default, especially to main branch.
Once your code is tested, your changes will be merged to the `main` branch in next cycle.

### Code Guidelines
  #### Functions:
  1. All functions or methods are named lower case and snake case
  2. Must have explanation of their purpose. Write explanation surrounded in `''' Explanation '''` under the definition `def function() -> None:`. Example:
      ```python
      def function() -> None:
        '''
        This function does nothing, it's just an example for explanation placement!
        '''
      ```
  4. The Types `(str, list, int, list[str], int | float)` for the parameters and returns must be given. Example:
      ```python
      def function(param1: str, param2: list[str], param3: int) -> str:
      ```
  5. Putting all that together some valid examples for function or method declarations would be as follows.
      ```python
      def function_name_in_camel_case(parameter1: driver, parameter2: str) -> list[str] | ValueError:
        '''
        This function is an example for code guidelines
        '''
        return [parameter2, parameter2.lower()]
      ```
  6. The hashtag comments on top of functions are optional, which are intended for developers `# Comments for developers`.
      ```python
      # Enter input text function
      def text_input_by_ID(driver: WebDriver, id: str, value: str, time: float=5.0) -> None | Exception:
          '''
          Enters `value` into the input field with the given `id` if found, else throws NotFoundException.
          - `time` is the max time to wait for the element to be found.
          '''
          username_field = WebDriverWait(driver, time).until(EC.presence_of_element_located((By.ID, id)))
          username_field.send_keys(Keys.CONTROL + "a")
          username_field.send_keys(value)
      
      ```
   
  #### Variables
  1. All variables must start with lower case, must be in explainable full words. If someone reads the variable name, it should be easy to understand what the variable stores.
  2. All local variables are camel case. Examples:
      ```python
      jobListingsElement = None
      ```
      ```python
      localBufferTime = 5.5
      ```
  3. All global variables are snake case. Example:
      ```
      total_runs = 1
      ```
  4. Mentioning types are optional.
      ```python
      localBufferTime: float | int = 5.5
      ```
  
  #### Configuration variables
  1. All config variables are treated as global variables. They have some extra guidelines.
  2. Must have variable setting explanation, and examples of valid values. Examples:
      ```python
      # Explanation of what this setting will do, and instructions to enter it correctly
      config_variable = "value1"    #  <Valid values examples, and NOTES> "value1", "value2", etc. Don't forget quotes ("")
      ```
      ```python
      # Do you want to randomize the search order for search_terms?
      randomize_search_order = False     # True of False, Note: True or False are case-sensitive
      ```
      ```python
      # Avoid applying to jobs if their required experience is above your current_experience. (Set value as -1 if you want to apply to all ignoring their required experience...)
      current_experience = 5             # Integers > -2 (Ex: -1, 0, 1, 2, 3, 4...)
      ```
      ```python
      # Search location, this will be filled in "City, state, or zip code" search box. If left empty as "", tool will not fill it.
      search_location = "United States"               # Some valid examples: "", "United States", "India", "Chicago, Illinois, United States", "90001, Los Angeles, California, United States", "Bengaluru, Karnataka, India", etc.

      ```
  4. Add the config variable in appropriate `/config/file`.
  5. Every config variable must be validated. Go to `/modules/validator.py` and add it over there. Example:
      For config variable `search_location = ""` found in `/config/search.py`, string validation is added in file `/modules/validator.py` under the method `def validate_search()`.
      ```python
      def validate_search() -> None | ValueError | TypeError:
          '''
          Validates all variables in the `/config/search.py` file.
          '''
          check_string(search_location, "search_location")
      ```

  [back to index](#-content)
  
  ### Attestation
  1. All contributions require proper attestion. Format for attestation:
  ```python
  ##> ------ <Your full name> : <github id> OR <email> - <Type of change> ------
      print("My contributions 😍") # Your code
  ##<
  ```
  2. Examples for proper attestation:
  New feature example
  ```python
  ##> ------ Sai Vignesh Golla : godsscion - Feature ------
  def alert_box(title: str, message: str) -> None:
    '''
    Shows an alert box with the given `title` and `message`.
    '''
    from pyautogui import alert
    return alert(title, message)

  ##<
  ```
  
  Bug fix example
  ```python
  def alert_box(title: str, message: str) -> None:
    '''
    Shows an alert box with the given `title` and `message`.
    '''
    from pyautogui import alert

  ##> ------ Sai Vignesh Golla : saivigneshgolla@outlook.com - Bug fix ------
    return alert(message, title)
  ##<
  ```

[back to index](#-content)

<br>

## 🤩 Feature List
(I'm yet to complete the documentation, I'm adding in more features, still in development)

#### General Features 🚀:

- Opens browser with default logged in google account (Yet to test with browsers having multiple profiles)
- **Auto Login**: If configured or already saved in browser (not saved passwords)
- Apply filters (Salary, Companies, Experience Level,... ) Must config
- Region specific searches
- Opens job search and searches key words
- Easy applies
- Auto Answers questions answered in config
- Collects urls of career page if have to Apply externally
- Collects HR Info
- Collects skills required (In Development)
- Collects experience required and skips if not applicable to you, must be configured
- Auto Filters jobs based on your experience and black list key words
- Skips blacklisted jobs
- Can be configured to skip jobs requiring Security Clearance
- You can add exceptions to blacklist key words
- Only applies to filtered jobs
- Auto selects next pages until it hits the quota you configured
- Selects your default resume
- Auto Submits
- Saves all the info of applied jobs, failed to apply jobs in excels and logs
- Takes screenshot of questions answered to fail, for future debugging
- Saves info of all questions, it's options, previous answer and current answer in application
- Option to overwrite previous answers
- Continuous applications non stop (beta)
- No need for fear of missing out, Goes through all possible filters and sorts combinations with each cycle if configured (Most Recent, Most Relevant, Newest First, Past 24 Hrs, Past Month, Past Week etc)
- Option to randomize the search order
- Run in background, headless browser
- Auto collects a looooooooooooooooooot of info about your jobs, check applied-jobs.excel and failed_jobs.excel for info after each run.
- Optional pause before submit application.
- Optional pause if stuck at a question.
- UI to manage easy applied jobs and external links.




#### Stealth features 🥸🤫:  
- Undetected Chromedriver to bypass anti-bot scripts (Browser, Undetected ChromeDriver versions must be compatible) (Beta) {If problem occurs uninstall and install undetected chromedriver, update browser, selenium and chromedriver}
- Click intervals can be randomized and increased to avoid suspicions
- Smooth Scrolls the elements into view before click

#### Upcoming Features or currently in development 🤖🛠️:
- Answer questions with help of chatGpt or other LLMs
- Humanize clicks and mouse movements for stealth 
- Auto send personalized messages to HR that accept messages
- Custom resume generator based on Skills required gathering (In Development)
- Customize resume for every job using LLMs ChatGPT (In Development). (Halted decision pending, will probably implement api or utilize other LLMs or Web Scrape)

#### Currently Broken 🥲😭: 
- All ChatGPT features:
    - ChatGPT Login 
    - ChatGPT resume chat window opener
      
[back to index](#-content)

<br>




## ✉️ Personal Project Note ❤️

Dear Individual Job Seeker,

This is a **personal automation project** designed to help YOU streamline YOUR individual job search process on LinkedIn.

### What This Personal Tool Does:
- Automatically searches for job positions based on YOUR preferences
- Fills out application forms with YOUR pre-configured responses
- Targets YOUR specific locations and experience levels
- Uses AI to answer complex questions intelligently with YOUR information
- Saves YOU time while maintaining quality applications

### Important Reminders:
- This is YOUR personal tool - configure it with YOUR information
- All data stays on YOUR local machine
- Use responsibly and in accordance with LinkedIn's terms of service
- This tool is for YOUR individual job search only

### Privacy & Personal Use:
- No data is shared externally (except with AI providers you choose)
- Your LinkedIn credentials remain private on your machine
- Your resume and personal information stay local
- This is not a service - it's YOUR personal automation tool

<br>

Best of luck with YOUR personal job search journey!

**This is your personal automation tool - use it responsibly for your individual job search.**

<br>
<br>

[back to index](#-content)

<br>

## 🗓️ Major Updates History:
### Jul 20, 2024
- Contributions from community have been added
- Better AI support, minor bug fixes

### Nov 28, 2024
- Patched to work for latest changes in Linkedin.
- Users can now select to follow or not follow companies when submitting application.
- Frameworks for future AI Developments have been added.
- AI can now be used to extract skills from job description. 

### Oct 16, 2024
- Framework for OpenAI API and Local LLMs
- Framework for RAG

### Sep 09, 2024
- Smarter Auto-fill for salaries and notice periods
- Robust Search location filter, will work in window mode (No need for full screen)
- Better logic for Select and Radio type questions
- Proper functioning of Decline to answer questions in Equal Employment opportunity questions
- Checkbox questions select fail bug fixed
- Annotations are clearer in instructions for setup

### Sep 07, 2024
- Annotations for developers
- Robust input validations
- Restructured config file
- Fixed pagination bug

### Aug 21, 2024
- Performance improvements (skip clicking on applied jobs and blacklisted companies)
- Stop when easy apply application limit is reached
- Added ability to discard from pause at submission dialogue box
- Added support for address input
- Bug fixed radio questions, added support for physical disability questions
- Added framework for future config file updates

### June 19, 2024
- Major Bug fixes (Text Area type questions)
- Made uploading default resume as not required

### May 15, 2024
- Added functionality for textarea type questions `summary`, `cover_letter`(Summary, Cover letter); checkbox type questions (acknowledgements)
- Added feature to skip irrelevant jobs based on `bad_words` 
- Improved performance for answering questions
- Logic change for masters students skipping
- Change variable names `blacklist_exceptions` -> `about_company_good_words` and `blacklist_words` -> `about_company_bad_words`
- Added session summary for logs
- Added option to turn off "Pause before Submit" until next run

### May 05, 2024
- For questions similar to "What is your current location?", City posted in Job description will be posted as the answer if `current_city` is left empty in the configuration
- Added option to over write previously saved answers for a question `overwrite_previous_answers`
- Tool will now save previous answer of a question
- Tool will now collect all available options for a Radio type or Select type question
- Major update in answering logic for Easy Apply Application questions
- Added Safe mode option for quick stable launches `safe_mode`

### May 04, 2024
- Added option to fill in "City, state, or zip code" search box `search_location`
- Bug fixes in answering City or location question


[back to index](#-content)

<br>

## 📜 Personal Use Disclaimer

**This program is a PERSONAL AUTOMATION TOOL for individual job seekers only. By using this program, you acknowledge and agree to the following:**

### Personal Use Only
- This tool is designed for **individual, personal job search purposes only**
- **NOT for commercial use, redistribution, or use by/for others**
- You are responsible for configuring it with YOUR own information
- You use this tool for YOUR own job applications only

### Legal Compliance
- You must comply with LinkedIn's Terms of Service and policies
- You are responsible for ensuring your usage complies with applicable laws
- Web scraping and automation may violate platform terms - use at your own risk
- You bear full responsibility for any consequences of using this tool

### Privacy & Security
- All personal data (credentials, resume, etc.) stays on YOUR local machine
- You are responsible for keeping your credentials and personal information secure
- This is not a service - it's a personal tool you run on your own computer

### No Warranties
- This tool is provided "as-is" without any warranties or guarantees
- The author bears no responsibility for any damages, account suspensions, or legal issues
- Usage is entirely at your own risk

**By using this personal automation tool, you accept full responsibility for its use and any consequences thereof.**


## 🏛️ Terms and Conditions

Please consider the following:

- **LinkedIn Policies**: LinkedIn has specific policies regarding web scraping and data collection. The responsibility to review and comply with these policies before engaging, interacting, or undertaking any actions with this program bears upon yourself. Be aware of the limitations and restrictions imposed by LinkedIn to avoid any potential violation(s).

- **No Warranties or Guarantees**: This program is provided as-is, without any warranties or guarantees of any kind. The accuracy, reliability, and effectiveness of the program cannot be guaranteed. Use it at your own risk.

- **Disclaimer of Liability**: The creators and contributors of this program shall not be held responsible or liable for any damages or consequences arising from the direct or indirect use, interaction, or actions performed with this program. This includes but is not limited to any legal issues, loss of data, or other damages incurred.

- **Use at Your Own Risk**: It is important to exercise caution and ensure that your usage, interactions, and actions with this program comply with the applicable laws and regulations. Understand the potential risks and consequences associated with web scraping and data collection activities.

- **Chrome Driver**: This program utilizes the Chrome Driver for web scraping. Please review and comply with the terms and conditions specified for [Chrome Driver](https://chromedriver.chromium.org/home).


## ⚖️ License

Copyright (C) 2024 AutomateJobs Contributors

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.

See [AGPLv3 LICENSE](LICENSE) for more info.


<br>

[back to index](#-content)

<br>

## 🐧 Contact & Support
- **GitHub Repository** : Check the repository for latest updates
- **Issues** : Report bugs and feature requests through GitHub Issues
- **Documentation** : Comprehensive setup and configuration guide in README


#### ℹ️ Version: 1.0.0 - AutomateJobs Tool

---

**⚠️ REMEMBER: This is YOUR personal job search automation tool. Use it responsibly for YOUR individual job applications only.**

[back to the top](#automatejobs---personal-linkedin-job-application-bot-)
