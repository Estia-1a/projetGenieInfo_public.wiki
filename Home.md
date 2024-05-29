Welcome to the projetGenieInfo_public wiki!
This is where you will find documentation relative to your project (e.g., explanation of how an image file is used in your program).

if you are looking to [Set up the project](https://github.com/Estia-1a/projetGenieInfo_public/wiki/Set-up)
if you are looking to [start your project](https://github.com/Estia-1a/projetGenieInfo_public/wiki/How-to-start-working)

# Educational Goals of the Class

In this class you will learn: 
* To start and manage a software development project:
  * Organize features to be developed
  * Set up milestones to reach  
  * Test your code
* To use libraries
* To use a version control system
* To practice c programming


# Evaluation
The evaluation is two parts : 
 - 8/20 on the project
 - 12/20 table QCM and Code production on moodle with safe exam browser. 

## Project evaluation 
You will be automatically evaluated based on how many functionalities you developed (issues) and how many milestones you managed to complete.
Fairly simple: To get a passing grade (E), you need to complete at least the 2 first milestones. 
The more milestones you complete after that, the better your grade.

You can check by yourself how many tests your program passed or failed every day based on your current `main` branch on GitHub.
A Continuous Integration is set up in your git repository. 
This means that the tests will check if your new version passes new tests, but also previous ones (to prevent regression). 
The tests simply consist in comparisons between: 
 
 * The output your program generates (e.g. `freud.exe -f images/input/test.jpg -c color_blue` ==> generate a blue colored version of the input image) and,
 * The output of our own program for the same test and with the same input image. 

If it is different, someone has an error. 
If you think our version is having a problem, do not hesitate to [open an issue](https://github.com/Estia-1a/projetGenieInfo_public/issues) so that we can investigate further.

**Important** If you find a bug or problem in our version of the program, your grade will positively reflect that! 
Open issues to keep track of your contributions.



# Freud - an image analyst

You program will consist in a utility tool to perform various actions on image files (e.g., rotate, crop, scale, re-color, etc).
We set up milestones and issues with progressive difficulty.
Your task is to implement the features described in each issues.

**Extra**

If you made enough progress and want to implement features not proposed in our list, do not hesitate to [propose an issue](https://github.com/Estia-1a/projetGenieInfo_public/issues) in this public repository and assign the `feature_proposal` label.
You should clearly explain what the feature is about, and the algorithm it should use (include online references if necessary).
We will then:
* Validate or invalidate the request (based on complexity, etc)
* Let you implement the feature
* Implement our own version for automatic evaluation
* Include the feature in future version of this course and credit your team
