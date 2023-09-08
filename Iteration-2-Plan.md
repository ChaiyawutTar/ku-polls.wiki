# Milestone Iteration 2: Enhancing Functionality and User Experience

## Goal
The primary goal of this iteration is to further enhance the web app's functionality, navigation, and user experience. We aim to improve the user interface, add features like poll end dates, and ensure a more user-friendly experience for both visitors and administrators.

## Features

1. **Poll End Dates**
   - **Feature**: Implement end dates for polls.
   - **Task**: Update the poll model to include an "end date" field.
   - **Task**: Implement logic to prevent voting on a poll after its end date.
   - **Task**: Add unit tests to ensure the end date functionality is working correctly.

2. **Question Methods**
   - **Feature**: Enhance the poll question model with methods for checking if it's published and if a user can vote.
   - **Task**: Implement `is_published` and `can_vote` methods in the poll question model.
   - **Task**: Create unit tests to validate the correctness of these methods.

3. **Improved Navigation**
   - **Feature**: Enhance navigation throughout the application for a more user-friendly experience.
   - **Task**: Add clear navigation links on each page, allowing visitors to easily return to the polls list or view results without voting.

4. **Direct Navigation to Results**
   - **Feature**: Allow visitors to navigate directly to the poll results page without having to vote.
   - **Task**: Implement a user-friendly mechanism on the polls index page for accessing poll results.

5. **Formatting Improvements**
   - **Feature**: Improve the visual formatting of both the poll detail and poll results pages.
   - **Task**: Enhance the presentation of poll information to make it clear and appealing to users.

6. **Handling Unpublished Polls**
   - **Feature**: Implement a mechanism to handle cases where visitors enter the URL of an unpublished poll.
   - **Task**: Set up a redirection system to guide users back to the polls list page to prevent unauthorized access.

7. **Configuration Separation**
   - **Feature**: Continue separating sensitive configuration data from the codebase to enhance security.
   - **Task**: Ensure that configuration settings are stored securely and are easily maintainable.

8. **Automated Testing**
   - **Feature**: Establish automated unit testing and code coverage measurement.
   - **Task**: Configure automated unit tests to run during development to catch any code regressions.
   - **Task**: Implement code coverage measurement to assess the effectiveness of unit test coverage.

## Milestone
By the end of Milestone Iteration 2, we expect to have achieved the following:
- Improved navigation and user experience within the web application.
- Implementation of end dates for polls to restrict voting after the specified date.
- Methods for checking if poll questions are published and if users can vote.
- Formatting enhancements for better presentation of poll information.
- Enhanced security through the separation of configuration data.
- Automated unit testing and code coverage measurement for improved code quality.
