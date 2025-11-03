# FitForge - AI-Powered Wellness Platform

<div align="center">
<img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</div>

## About FitForge

FitForge is an innovative Flask-based web application that leverages artificial intelligence to help people achieve their wellness goals. With an intuitive interface and smart features, FitForge empowers users to take control of their fitness journey and build healthier habits.

**Built for AITEX Summit Fall 2025** - Online Global Event, November 1-2, 2025
Track: AI for Good

## Features
- **Personalized Workouts:** FitForge creates customized workout plans tailored to your preferences, fitness level, and personal goals.

![transformation_gif](demo-images/transformation.gif)

- **Calorie Tracking:** Instantly calculate nutritional information for any food item to help you make informed dietary choices.

![caloriecounter_gif](demo-images/caloriecounter.gif)

- **Smart Recipe Generator:** FitForge generates personalized healthy recipes based on your dietary preferences, including vegan, gluten-free, and lactose-free options.

![recipe_gif](demo-images/recipe.gif)

- **BMI Calculator:** Our streamlined BMI calculator provides quick insights into your current health metrics and overall wellness status.

![bmiindex_gif](demo-images/bmiindex.gif)

- **AI Wellness Coach:** Chat with our intelligent AI assistant to get answers about fitness, nutrition, health goals, and track your progress over time.

![aiassistant](demo-images/aiassistant.gif)


## Getting Started

Follow these steps to get FitForge up and running on your local machine:

1. **Navigate to the app directory:**
   ```sh
   cd app
   
2. **Create a Virtual Environment:**
     ```sh
     python -m venv venv
     Linux: source venv/bin/activate
     Windows: venv\Scripts\activate

3. **Install Dependencies:**
      ```sh
      pip install requests, asyncio

4. **Create an env_vars.txt file in the app directory with the following content:**
   ```sh
   USERNAME=<MindsDB Cloud Username>
   PASSWORD=<MindsDB Cloud Password>
   
5. **Run the Application:**
   ```sh
   flask run
   
6. **Access the Application:**
     ```sh
     Open your web browser and navigate to http://localhost:5000 to access FitForge.

## License
FitForge is licensed under the MIT License.
