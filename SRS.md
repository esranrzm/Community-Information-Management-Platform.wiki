🧍 USER REQUIREMENTS
1.	The system shall allow a new user to register by providing required information (email, name, surname, username, password, profession, date of birth, and consent).
2.	The system shall validate user input during registration and display inline error messages for invalid fields.
3.	The system shall log in a user automatically after successful registration.
4.	The system shall allow registered users to log in using a valid username/email and password.
5.	The system shall deny access if credentials are invalid and display an appropriate error message.
6.	The system shall allow authenticated users to log out securely.
7.	The system shall allow users to view their profile information.
8.	The system shall allow users to edit their email, username, profession, and profile photo.
9.	The system shall validate edited fields (e.g., email format, username uniqueness).
10.	The system shall allow users to change their password after verifying the current one.
11.	The system shall allow users to permanently delete their account upon confirmation.

🌐 COMMUNITY REQUIREMENTS
1.	The system shall display all available communities with title and description.
2.	The system shall allow users to search communities by title or description.
3.	The system shall allow users to filter search results dynamically as they type.
4.	The system shall display communities created and contributed to by the user under separate tabs.
5.	The system shall allow authenticated users to view community details, including contributions and discussions.
6.	The system shall allow authenticated users to create new communities by providing a title, description, and custom data schema.
7.	The system shall assign the community creator as the space creator.
8.	The system shall allow space creators to define and modify custom data schemas (field names, types, required/optional).

🧾 CONTRIBUTION REQUIREMENTS
1.	The system shall allow members to submit structured contributions based on a community’s schema.
2.	The system shall validate contributions against the schema rules and field formats.
3.	The system shall allow users to view all contributions within a community.
4.	The system shall allow users to sort and filter contributions by field values and date.

💬 DISCUSSION & INTERACTION REQUIREMENTS
1.	The system shall allow members to comment on contributions.
2.	The system shall display comments in threaded format.
3.	The system shall allow users to edit or delete their own comments.

🧠 AI-POWERED FEATURES
1.	The system shall allow users to generate an AI-based summary of discussions and contributions in a community.
2.	The system shall send community content to an external AI API and display the returned summary text.

🧭 NAVIGATION REQUIREMENTS
1.	The system shall provide a consistent navigation menu accessible throughout the application.
2.	The system shall include links to “Profile,” “My Communities,” “Create Community,” and “Logout.”
3.	The system shall prevent navigation to authenticated pages after a user logs out.

🔒 SECURITY REQUIREMENTS
1.	The system shall hash all passwords using bcrypt or an equivalent secure algorithm.
2.	The system shall never store passwords in plain text.
3.	The system shall generate secure session tokens for each login session.
4.	The system shall allow password reset only through secure, token-based verification.

🎨 USABILITY REQUIREMENTS
1.	The system shall provide an intuitive and consistent user interface.
2.	The system shall display clear error messages and confirmation dialogs.
3.	The system shall show loading indicators during asynchronous operations.

⚙️ MAINTAINABILITY & TECHNICAL REQUIREMENTS
1.	The system shall provide unit tests for core functionalities.
2.	The system shall include API documentation, code documentation, and deployment guidelines.
3.	The system shall follow RESTful API conventions and use JSON for all data exchange.
4.	The system shall handle errors gracefully and display user-friendly messages.
