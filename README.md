# Movie Poster Planner

My app helps movie executives decide the best poster style for their movie by looking at correlations between movie style, genre, earnings, and reviews.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
 My user would be movie executives. They have to figure out what is the best approach to creating a poster to advertise a movie. Different aspects and features of posters give customers different ideas and expectations for what they movie will be, so they must find the best way to portray the story they want customers to see. Without my app, it is difficult know how customers view different posters and how it relates to overall earnings.

## What it does
My app answers three questions:
1. **Sub-question 1:** **Customer perspective** - Is there a correlation between IMDB scores and earnings?
2. **Sub-question 2:** **AI Description** - Can AI read and give descriptions between different types of posters for easy comparison?
3. **Sub-question 3:** **Poster performance** - Do certain styles of posters correlate to certain earnings thresholds?
4. **Sub-question 4:** **Project Planning** - Can AI suggest the best poster and director to optimize earnings based on a movie description?
## Data
- The [Movies Dataset](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows)) on Kaggle, collected in 2020. The dataset is shared under public domain by its creator.
- 2 new columns were created, Poster Image & Poster Description. Gemini 3.5 Flash was used to analyze the posters and give a brief description to make it easier for the API to analyze the posters


## Built with
- Python and pandas, in Google Colab
- Coming soon: Google Gemini API (Free tier)

## How to run it
To run the code, run the code to have an API assign poster styles to a list of 1000 movies. Using that info there is data analysis leading up to a final model. On the final model, replace the "movie_overview" with a suggested movie plot. Based on that plot, the API will predict the genre and provide suggestions for directors and poster style to optimize gross earnings. The next cell will make a earnings estimate based on the previous data analysis

## Example output
-**User input:** movies_overview = "2 friends go on a crazy adventure to save their dog on another planet"
-**Output**
This movie overview seems like it would best fit in the genres of Action, Adventure and Sci-Fi

Based on genre, the best poster style would be massive scale

The shortlist of directors that will most likely make this project successful are:
Gareth Edwards
J.J. Abrams
Anthony Russo
Steven Spielberg
Joss Whedon

A Action, Adventure, Sci-Fi movie directed by Gareth Edwards with a massive scale poster would gross around $9,819,480,143.89 
## AI Use Disclosure
- Gemini 3.5 Flash was used to make a preliminary pass through the poster designs to create a description that could be more easily read in the model
- Gemini 3.5 Flash was also used to debug the section of code where the poster styles are assigned. This is primarily to get around errors caused by the API timing out or running out of tokens
- Gemini 3.5 Flash was also used to identify the source of errors and aid in correcting them. 
- The model as a whole uses a Google Gemini API (free tier) to analyze the poster descriptions and assign a poster style. It is also used to estimate the genre of the movie_overview

## Author
Collin Adcox
