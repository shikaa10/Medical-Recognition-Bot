 # AI-Powered Medical Image Recognizer

This Flask-based web application uses Google’s Generative AI models to create detailed, clinically accurate medical descriptions for uploaded images.
It validates that the image is medically relevant before showing results, ensuring high-quality, domain-specific outputs.

I built this project to explore AI in healthcare, practice Flask web development, and integrate Google Generative AI APIs into real-world scenarios.

# Tech Stack
Python (Flask)
Google-GenerativeAI API
HTML/CSS for UI



## Installation Steps

### Option 1: Installation from GitHub

Follow these steps to install and set up the project directly from the GitHub repository:

1. **Clone the Repository**
   - Open your terminal or command prompt.
   - Navigate to the directory where you want to install the project.
   - Run the following command to clone the GitHub repository:

     git clone https://github.com/KalyanMurapaka45/--------------------.git


2. **Create a Virtual Environment** (Optional but recommended)
   - It's a good practice to create a virtual environment to manage project dependencies. Run the following command:

     conda create -p <Environment_Name> python==<python version> -y


3. **Activate the Virtual Environment** (Optional)
   - Activate the virtual environment based on your operating system:
       conda activate <Environment_Name>/


4. **Install Dependencies**
   - Navigate to the project directory:
     cd [project_directory]
   - Run the following command to install project dependencies:
     pip install -r requirements.txt

5. **Run the Project**
   - Start the project by running the appropriate command.
     python app.py

6. **Access the Project**
   - Open a web browser or the appropriate client to access the project.<br>

## How It Works
User uploads an image through the web interface.

Pro-Vision Model generates detailed medical descriptions.

Pro Model validates if the content is medical-related.

If valid → show results; if not → request correct input.

## Future Improvements

More polished UI with animations.

Multi-language support for generated content.

Enhanced error handling for API failures.

Option to save results to PDF or database.



