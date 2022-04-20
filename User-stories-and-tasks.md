1. As an AuthenticatedUser, I want to be able to sign in so that I can use the app

| Tasks | |
|-|-|
| Active ||
| Completed |<ul><li>Create Sign in page that accepts email and password</li><li> Implement Firebase Authentication in AppGyver</li><li> Implement Firebase Authentication in Firebase|
| Backlog | |


2. As a GoalTracker, I want to set the goals for my body, so that I can track and achieve them

| Tasks | |
|-|-|
| Active | |
| Completed |<ul><li>Create a Goal page with different goal button (weight loss, maintain weight, weight gain)</li><li> Implement flow function to set the particular goal (One flow function for one goal)</li><li> Highlight or toggle the goal using some style and formula for the button</li><li> Implement flow functions and navigate to next page</li><li>Create a Goal document in the firebase database</li><li>Create a data resource "Goal" with the similar schema as in firebase</li><li> Using this Store the goal of the user |
| Backlog ||


3. As a CalorieCalculatorUser, I want to calculate my BMR, based on my activity level

| Tasks | |
|-|-|
| Active |  |
| Completed |<ul><li>Create a Activity level page with different activity level button (Sedentary, Lightly active, Moderate active, Very active)</li><li> Implement flow function to set the particlar activity (One flow function for one activity)</li><li> Highlight or toggle the activity using some style and formula for the button</li><li>Implement flow functions and navigate to next page</li><li>Create a Activity document in the firebase database</li><li>Create a data resource "Activity" with the similar schema as in firebase database</li><li> Using this store the data of the user on the signup page| |
| Backlog | |


4. As a CalorieCalculatorUser, I want to know how many calories I can consume, so that I can achieve my weight goals

| Tasks | |
|-|-|
| Active | |
| Completed |<ul><li>Create a UserData page in which user can feed their data (weight, height, age, goal weight, gender)</li><li>Create radio buttons for measure preference ("English/Imperial" and "Metric")</li><li>Implement the flow functions for radio buttons</li><li> Implement flow function to calculate the total calories</li><li> Implement the flow function to navigate to next page based on input of values(goal weight and current weight)</li><li>Create a UserProfile document in the firebase database</li><li>Create a data resource "UserProfile" with the similar schema as in firebase database</li><li> Using this store the data of the user on the signup page|
| Backlog ||


5. As a GoalTracker, I want to set the weekly goals, so that I can track and record them

| Tasks | |
|-|-|
| Active | |
| Completed |<ul><li>Create  Weekly goal pages (Weekly lose and weekly gain) with different goal button (eg. Lose 0.5 lb/ 0.25 kg, Gain 0.5 lb/ 0.25 kg) respectively</li><li> Implement flow function to set the particular goal (One flow function for one goal)</li><li> Highlight or toggle the goal using some style and formula for the button</li><li> Implement flow functions and navigate to next page to display the result of Total calories using the page parameter and selection of weekly goal</li><li>Create a WeekGoal document in the firebase database</li><li>Create a data resource "WeekGoal" with the similar schema as in firebase</li><li> Using this Store the  weekly goal of the user |
| Backlog | |

6. As a NewUser, I want to create an account, so that I can sign up and see the Total calories required based on my goal

| Tasks | |
|-|-|
| Active |<ul><li>Create record of the user data and save it back in database</li><li>Implement flow function and navigate to the next page|
| Completed |<ul><li>Create Sign up page that accepts email and password</li><li>Button to New user can be added</li><li>Implement flow functions to create new account</li><li>Create the data variables corresponding to the data resources to create the record</li><li>Implement the flow functions to create record of all the documents in the database</li><li>Implement the different flow functions and logic to get the desired output based on user selection</li><li>Implement the formulas to calculate the total calories required for the user based on goal, user data, weekly goal</li><li>Implement flow functions and navigate to the home page to see the total calories|
| Backlog | |