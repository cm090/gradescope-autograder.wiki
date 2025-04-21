This document provides a step-by-step guide to exporting submissions from Gradescope and running student code in Eclipse.

## Export submissions

1. Open the assignment page on Gradescope.
2. Navigate to the *Review Grades* tab (1) and click the *Export Submissions* button (2).

   ![image](https://github.com/user-attachments/assets/b269ca7d-aaf2-4f5e-9560-02a6c932b780)

3. The export will start automatically if it hasn't been run recently.
4. When the export is complete, click the *Download Submissions* button (1). A link will also be sent to your email.

   ![image](https://github.com/user-attachments/assets/3b15d532-7a35-4a02-84a2-ffa801ff01f5)

## Run the file tool

1. Download the file tool from [link.canon.click/autograder/filetool](https://link.canon.click/autograder/filetool).
2. Make sure JDK17 or higher is installed on your computer. The file tool will not open if JDK is missing. You can download the correct version of OpenJDK [here](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17).
3. Double click the downloaded `AutograderFileTool.jar` file to open.
4. Follow the instructions in the window to select the starter code directory (1), student submission directory (2), and output location (3, optional). Click *GENERATE STUDENT PROJECTS FOR GRADING* (4) to process the submissions.

   **Hint:** the student submission directory should be `assignment_<number>_export` if exported from Gradescope.

   **Recommendation:** Leave the *Anonymous grading* option (not shown) selected for submissions to be automatically sorted by upload time.

   ![image](https://github.com/user-attachments/assets/bd286d4f-d1ec-4a3c-a9db-b14ec714d340)

5. Check the logs to see that the projects were generated successfully. Results will be in the previously specified workspace output directory.

## Import to Eclipse

1. Open Eclipse to the default project view. The selected workspace does not have to be the output directory, but it can be.
2. We recommend creating a new working set. In the *Package Explorer* view (1), click on the 3 dots (2) and select *Configure Working Sets* (3).

   ![image](https://github.com/user-attachments/assets/951e7fdc-2880-4d14-89ee-f7839ad96fad)

3. Click the *New* button (1) to create a working set. Provide a name (2) and click *Finish* (3). You do not have to add Java projects to the working set at this time.

   ![image](https://github.com/user-attachments/assets/c1d638a0-c65f-4173-87ce-2a2632f4e2ac)

4. In the *Package Explorer* view, right click on the new working set (1). Select the *Import* option (2).

   ![image](https://github.com/user-attachments/assets/59d29d9f-21af-4309-969c-f8268b5ab988)

5. From the *General* tab (1), select the *Existing Projects into Workspace* option (2) and click *Next* (3).

   ![image](https://github.com/user-attachments/assets/8cb90b5f-a09d-47da-b0f5-9d2b4ecf7caa)

6. Select the *Root directory* option (1) and navigate to file tool output directory (2). Make sure *Add projects to working sets is enabled and the new working set you created is selected (3). Click *Finish* (4) to import the projects.

   ![image](https://github.com/user-attachments/assets/7386314a-cf1d-4afa-a9bd-42c4f9dcf2cd)

7. If the projects are sorted in alphanumerical order, the first student to submit their work to Gradescope will show up at the top of the list. When assigning grades in Gradescope, make sure the student names match the selected Eclipse project to avoid incorrect scores.

   Anonymous submissions will display as `1_of_<total>` and are in the same order as on Gradescope.