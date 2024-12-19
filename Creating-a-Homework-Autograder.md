**Note**: The builder tool automates this process. With the autograder template and starter code on your machine, download and run [this executable](https://github.com/cm090/gradescope-autograder/releases/download/latest/AutograderBuilder.jar).

### Follow the steps below if you are creating an autograder without the builder tool

1. Make sure you have cloned the [repository](https://github.com/cm090/gradescope-autograder) and have the homework starter code on your computer before continuing.
2. Copy the `templates/homework` folder to a location outside of the repository.
3. In the copied folder open the `src` directory. Copy the starter code files to this location using the following guidelines:
    - Only copy the files that students are **not** expected to modify (e.g. unit tests, interfaces).
    - Keep the package/folder structure the same as it's displayed originally (see the example below: left is the starter code structure, and right is the autograder structure).

![Repo structure](https://github.com/cm090/gradescope-autograder/assets/22649817/319d461e-4090-4be6-a42a-d5be70240da8)
![Autograder structure](https://github.com/cm090/gradescope-autograder/assets/22649817/18c97373-e909-4e19-a540-c8093bc60974)

3. Update the `config.json` file in the copied folder with the following attributes:
    - Classes: a list of all packages containing test classes and their point values. For the example above, the only test class listed is `HWTest` because we don't include packages with only a `RunAllTests.java` file. Leaving the weight as `-1` automatically assigns the package scores, and this is sufficient for most homework assignments.
    - Test visibility: changes how the test cases are displayed on Gradescope. Options inlcude `visible`, `hidden`, `after_due_date`, and `after_published`. It is sufficient to leave this value as is for homework assignments.
    - Timeout (in seconds): automatically stops a running test after a set time period. This is useful for student submissions that result in an unhandled infinite loop. It is sufficient to leave this value as is for homework assignments.
    - Extra credit amount: sets a number of tests to count for extra credit. This must be used with `-1` package weights only for proper calculation. It is sufficient to leave this as is for most homework assignments.
4. Zip the contents of the copied folder (not the folder itself) and set the file's name to `autograder.zip`.
5. On Gradescope, navigate to the homework assignment. Select the "Configure Autograder" menu item.
6. Click on the "Replace Autograder (.zip)" button and navigate to the `autograder.zip` file you created. Click "Update Autograder" and wait for the Docker image to build.
7. Use the "Test Autograder" option to upload a sample submission and ensure the correctness of the autograder. Make sure to delete your submission from the "Manage Submissions" section when finished.