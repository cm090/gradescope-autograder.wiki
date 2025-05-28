This document provides a step-by-step guide to creating a Gradescope assignment and uploading an autograder. 

## Create the assignment

**Note:** [Skip this section](#build-the-autograder) if the assignment has already been created.

1. Navigate to the Gradescope course page.
2. Click on the *Assignments* tab (1) and select the *Create Assignment* button (2).

   ![image](https://github.com/user-attachments/assets/5e92a802-f269-469f-956d-3d05ad96785d)

3. Choose *Programming Assignment* (1) as the assignment type and click *Next* (2).

   ![image](https://github.com/user-attachments/assets/33d339c0-2b04-436a-9d33-640f552975a8)

4. Provide the required information for the assignment:
   - Assignment name (1)
   - Autograder points (2)
   - Release date (3)
   - Due date (4)

   It is also recommended to enable manual grading (5) to change point values outside of what the autograder provides. This guide assumes the option is checked. Click the *Create Assignment* button (6) to continue.

   ![image](https://github.com/user-attachments/assets/0073a26f-5b20-4e12-9dfb-003291802383)

5. You will then be prompted to create the assignment outline. The autograder point value has been set for you. Add a *New Question* (1) with the title `Manual Grading` (2) and a point value of `0` (3). Click *Save Outline* (4) to continue.

   ![image](https://github.com/user-attachments/assets/7409e824-6b82-4bd3-b025-0d0e0b3d5ae1)

6. Select the *Create Rubric* tab (1) from the sidebar. Under the *Manual Grading* item, open the *Rubric Settings* (2). Uncheck both *Score Bounds* options (3, *Ceiling* and *Floor*) and click *Save* (4).

   ![image](https://github.com/user-attachments/assets/c509dda6-4529-4485-86b5-d36958fcf038)

7. Select the *Settings* tab (1) from the sidebar. Ensure the assignment is linked to a grade item in Moodle (2). Before the *Autograder Settings* section, disable the options to upload files from *GitHub* and *Bitbucket* (3). Use one of the following options to populate the *Ignored Files* textbox (4):
   - Allow specific files only (duplicate `!NameOfAllowedFile.java` for each file to include)
     ```
     *
     !NameOfAllowedFile.java
     ```
   - Allow all files except tests
     ```
     *Test*
     ```
   - Allow all `.java` files except tests
     ```
     *
     !*.java
     *Test*
     ```

Click *Save* (5) to complete the assignment setup.

   ![image](https://github.com/user-attachments/assets/a996585e-d131-4393-a1fd-f88b14dc563c)

   ![image](https://github.com/user-attachments/assets/cb629767-dcd2-4eb2-ac8e-3f90d7f2aa76)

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
   - Select the autograder template from the repo (1, `templates/autograded` in this case)
   - Provide a location to save the autograder (2)
   - Make sure the *Autograded* option is selected (3)
   - Navigate to the root directory of the starter code project (4, not `src`)
   - Select all `.java` files required for unit tests that will not be edited by the student (5)
     - Best practice is to select all Java code files, then unselect the ones students are expected to modify (and upload) themselves.
   - Set the Type to `homework` if applicable (6)
   - Update any other parameters if applicable:
     - *Extra credit amount*: the number of tests (not packages) to mark as extra credit. Requires that package weights and drops are unchanged.
     - *Starter code download*: link to download exam code. Change when creating an exam autograder.
     - *Test visibility*: determine when test results are shown to students, if at all. Supported values are `hidden`, `after_due_date`, `after_published`, and `visible`.
    - *Timeout seconds*: the amount of time a single test can run for before it automatically fails.
   - **IMPORTANT:** Edit the *Classes* list (7) to only include those that contain unit tests that are meant for the autograder to run (8, will usually have `Test` in the package name)
     - For example, if you have the following packages:
       - `code` with starter code and a test runner
       - `codeTest` with unit tests against starter code

       you will select all Java files except for those the student will modify. In the package list editor, remove `code` and leave `codeTest` in the list. This is because `codeTest` has the unit test logic, but `code` only includes a runner file prior to student upload.
   - Update package *Weight* and test *Drop*s if applicable (9)
     - See the [grade calculations](#grade-calculations) section for more information

   ![image](https://github.com/user-attachments/assets/4ed353c0-0caa-4355-bf8f-58201ad36ba8)

   ![image](https://github.com/user-attachments/assets/fa201cdb-59ff-484c-b623-c383010c4a58)

   ![image](https://github.com/user-attachments/assets/53ed4cfb-acbc-41d2-b3d9-e73968ca5fd6)

   ![image](https://github.com/user-attachments/assets/f5d2736b-4f82-4aac-80ef-64715901e0ce)

5. After the builder tool processes, a window will open with the generated `autograder.zip` file.

### Grade calculations

The autograded template includes a few different ways to calculate assignment scores:
- **Test count** will take the average of all unit tests run against the assignment. This is the default calculation method if `weight` and `drop_lowest` values are left as default in the `config.json` file.
- **Drop lowest** will prevent a predetermined number of tests from counting against the score of a package. This is typically used when a student is asked to complete 3 of 4 problems to receive full credit, for example. In the config for the package to drop tests from, edit the `drop_lowest` attribute to be the number of tests to ignore.
- **Package weight** will set the maximum score of a package to a predetermined value rather than averaging all tests together. Edit the `weight` of a package to a nonnegative number to enable. Zero is supported to prevent a package from contributing to the overall score. All weights must be set if one package is changed (cannot be `-1` when using weights) and the weights must add up to the autograder score set on Gradescope.

The autograder will select the proper calculation method based on the data in `config.json`.

Calculation method priority:
1. Drop lowest (supports weighted packages)
2. Package weight
3. Test count

## Upload the autograder

1. Navigate to the appropriate assignment on Gradescope.
2. Open the *Configure Autograder* tab (1) from the sidebar.
3. Upload the `autograder.zip` file generated previously by clicking the *Replace Autograder* button (2).
4. Ensure the following options are selected (3):
   - Base Image OS: Ubuntu
   - Base Image Version: 22.04
   - Base Image Variant: JDK 17
5. Click the *Update Autograder* button (4) and wait for the *Image Status* to display as *built* (5).

   ![image](https://github.com/user-attachments/assets/df84c29f-3638-471d-aca2-62f354db43cd)

## Test the autograder

To thoroughly test the autograder, use the *Test Autograder* link with the following variations:
- The original starter code
- A partially complete solution (<100%)
- A complete solution (100%)
- Missing required files

Ensure the autograder outputs scores and error messages as expected.