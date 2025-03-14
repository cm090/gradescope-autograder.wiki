This document provides a step-by-step guide to creating a Gradescope assignment and uploading an autograder. 

## Create the assignment

**Note:** [Skip this section](#build-the-autograder) if the assignment has already been created.

1. Navigate to the Gradescope course page.
2. Click on the *Assignments* tab and select the *Create Assignment* button.
3. Choose *Programming Assignment* as the assignment type and click *Next*.
4. Provide the required information for the assignment:
   - Assignment name
   - Autograder points
   - Release date
   - Due date

   It is also recommended to enable manual grading to change point values outside of what the autograder provides. This guide assumes the option is checked. Click the *Create Assignment* button to continue.
5. You will then be prompted to create the assignment outline. The autograder point value has been set for you. Add a *New Question* with the title `Manual Grading` and a point value of `0`. Click *Save Outline* to continue.
6. Select the *Create Rubric* tab from the sidebar. Under the *Manual Grading* item, open the *Rubric Settings*. Uncheck both *Score Bounds* options (*Ceiling* and *Floor*) and click *Save*.
7. Select the *Settings* tab from the sidebar. Ensure the assignment is linked to a grade item in Moodle. Before the *Autograder Settings* section, disable the options to upload files from *GitHub* and *Bitbucket*. Use the *Configuration* section from [this guide](https://github.com/cm090/gradescope-autograder/blob/main/resources/Create%20an%20Autograder%20Assignment.pdf) to populate the *Ignored Files* textbox. Click *Save* to complete the assignment setup.

## Build the autograder

**Note:** This guide assumes that you have Git installed on your local machine and are familiar with basic software engineering tasks.

1. Download the latest version of this repository.
   - If you don't have the repo yet, run the following command in the directory you want to save it to:
     ```bash
     git clone https://github.com/cm090/gradescope-autograder
     ```
   - If you already have the repo on your machine, run the following command in the `gradescope-autograder` directory:
     ```bash
     git pull
     ```
2. Ensure the starter code for the assignment to be created is downloaded on your machine.
3. Download the [builder tool](https://github.com/cm090/gradescope-autograder/releases/download/latest/AutograderBuilder.jar).
4. Run the builder tool and follow the wizard prompts:
   - Select the autograder template from the repo (`templates/autograded` in this case)
   - Provide a location to save the autograder
   - Make sure the *Autograded* option is selected
   - Navigate to the root directory of the starter code project (not `src`)
   - Select all `.java` files required for unit tests that will not be edited by the student
   - Set the Type to `homework` if applicable
   - Edit the *Classes* list to only include those that contain unit tests (will usually have `Test` in the package name)
   - Update package *Weight* and test *Drop*s if applicable
5. After the builder tool processes, a window will open with the generated `autograder.zip` file.

## Upload the autograder

1. Navigate to the appropriate assignment on Gradescope.
2. Open the *Configure Autograder* tab from the sidebar.
3. Upload the `autograder.zip` file generated previously by clicking the *Replace Autograder* button.
4. Ensure the following options are selected:
   - Base Image OS: Ubuntu
   - Base Image Version: 22.04
   - Base Image Variant: JDK 17
5. Click the *Update Autograder* button and wait for the *Image Status* to display as *built*.

## Testing the Autograder

To thoroughly test the autograder, use the *Test Autograder* link with the following variations:
- The original starter code
- A partially complete solution (<100%)
- A complete solution (100%)
- Missing required files

Ensure the autograder outputs scores and error messages as expected.