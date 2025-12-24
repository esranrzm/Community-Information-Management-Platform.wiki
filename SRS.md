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
12.	The system shall allow users to view other users' profiles by username.
13.	The system shall allow users to search for other users by name.


👥 ADMIN REQUIREMENTS
1.	The system shall provide an admin dashboard accessible only to users with admin privileges.
2.	The system shall display system statistics including total users, communities, and tabs.
3.	The system shall allow administrators to view all users in the system.
4.	The system shall allow administrators to search users by username, name, surname, or date of birth.
5.	The system shall allow administrators to sort user lists by username, name, surname, or date of birth (by age).
6.	The system shall allow administrators to delete user accounts.
7.	The system shall allow administrators to view all communities in the system.
8.	The system shall allow administrators to search communities by title, description, or creator.
9.	The system shall allow administrators to sort community lists by title, creation date, or number of tabs.
10.	The system shall allow administrators to view all tabs in the system.
11.	The system shall allow administrators to search tabs by name or community ID.
12.	The system shall allow administrators to sort tab lists by community ID or number of inputs.
13.	The system shall allow administrators to perform all community management operations (create, update, delete).

🌐 COMMUNITY REQUIREMENTS
1.	The system shall display all available communities with title and description.
2.	The system shall allow users to search communities by title or description.
3.	The system shall allow users to filter search results dynamically as they type.
4.	The system shall display communities created and contributed to by the user under separate tabs.
5.	The system shall allow authenticated users to view community details, including contributions and discussions.
6.	The system shall allow authenticated users to create new communities by providing a title, description, and custom data schema.
7.	The system shall assign the community creator as the space creator.
8.	The system shall allow community creators to define and modify the structure, including tabs and input types.
9.	The system shall allow community creators to update the community title and description.
10.	The system shall allow community creators or administrators to delete communities.
11.	The system shall enforce a maximum limit of 10 tabs per community.
12.	The system shall allow creators to organize community data into multiple tabs with custom names, colors, and descriptions.

📑 TAB REQUIREMENTS
1.	The system shall allow community creators to add tabs to their communities.
2.	The system shall allow community creators to modify tab properties (name, color, description).
3.	The system shall allow community creators to delete tabs from their communities.
4.	The system shall allow community creators to configure input types for each tab.
5.	The system shall display tabs with their assigned colors for visual organization.
6.	The system shall maintain tab display order within each community.

📝 INPUT TYPE REQUIREMENTS
1.	The system shall support the following input types: free text, dropdown list, multiple select, date, URL, and location.
2.	The system shall require dropdown and multiple select input types to have at least one option item defined.
3.	The system shall prevent free text, date, URL, and location input types from having option items.
4.	The system shall allow community creators to add input types to tabs during community creation or update.
5.	The system shall allow community creators to modify input type properties (name, type, items).
6.	The system shall allow community creators to delete input types from tabs.
7.	The system shall validate input type configurations according to their type requirements.

📅 INPUT REQUIREMENTS
1.	The system shall provide a date picker interface for date input types.
2.	The system shall prevent manual text entry in date input fields.
3.	The system shall require users to select dates using the date picker.
4.	The system shall store date values as strings in YYYY-MM-DD format.
5.	The system shall display selected dates when viewing or updating date inputs.
6.	The system shall allow users to enter URLs in URL input fields.
7.	The system shall store URL values as strings.
8.	The system shall display URLs as clickable links in input details.
9.	The system shall open URLs in a new browser tab when clicked.
10.	The system shall require users to select a country first before selecting a city for location inputs.
11.	The system shall provide a dropdown list of all countries for country selection.
12.	The system shall fetch cities for a selected country from an external API.
13.	The system shall display a loading indicator while fetching cities.
14.	The system shall disable country selection while cities are being fetched.
15.	The system shall allow users to proceed with an empty city if no cities are retrieved.
16.	The system shall provide an optional detailed address field with a maximum of 500 characters.
17.	The system shall store location data as a JSON string containing country, city, and address.
18.	The system shall parse and display location data showing country, city, and detailed address in input details.
19.	The system shall allow users to update location inputs with pre-filled country, city, and address values.

🧾 CONTRIBUTION REQUIREMENTS
1.	The system shall allow members to submit structured contributions based on a community’s schema.
2.	The system shall allow authenticated users to submit inputs (contributions) to community tabs based on the tab's input structure.
3.	The system shall validate inputs against the tab's input structure and field formats.
4.	The system shall require all mandatory fields to be filled before submission.
5.	The system shall allow users to view all inputs within a community tab.
6.	The system shall display input details, including creator name, contact information, creation date, and all input field values.
7.	The system shall allow users to update their own inputs.
8.	The system shall allow users to delete their own inputs.
9.	The system shall prevent users from updating or deleting inputs created by other users.
10.	The system shall allow users to search inputs by creator name or any input field value.
11.	The system shall allow users to filter inputs using advanced filter options.
12.	The system shall allow users to sort inputs by creation date in ascending or descending order.

🔍 SEARCH AND FILTER REQUIREMENTS
1.	The system shall provide a search box for filtering inputs within a community tab.
2.	The system shall search across creator names and all input field values, including nested items and parsed location data.
3.	The system shall provide an advanced filter dialog for filtering inputs by specific criteria.
4.	The system shall allow filtering dropdown and multiselect inputs by selecting desired values from available options.
5.	The system shall allow filtering free-text inputs using text-based search.
6.	The system shall allow filtering date inputs by selecting a date to show inputs with dates earlier than the selected date.
7.	The system shall allow filtering location inputs by selecting a country or a country and city from unique existing entries.
8.	The system shall display active filters as removable tags in the filter dialog.
9.	The system shall apply all selected filters simultaneously using AND logic.
10.	The system shall allow users to remove individual filters or clear all filters.
11.	The system shall update the filter button text to "Clear Filter" when filters are active.
12.	The system shall exclude URL input types from filter options.

💬 DISCUSSION & INTERACTION REQUIREMENTS
1.	The system shall allow members to comment on contributions.
2.	The system shall display comments in threaded format.
3.	The system shall allow users to edit or delete their own comments.

🧠 AI-POWERED FEATURES
1.	The system shall allow users to generate an AI-based summary of discussions and contributions in a community.
2.	The system shall send community content to an external AI API and display the returned summary text.

🧭 NAVIGATION REQUIREMENTS
1.	The system shall provide a consistent navigation menu accessible throughout the application.
2.	The system shall include links to "Profile," "My Communities," "Create Community," "All Users" (for authenticated users), and "Logout."
3.	The system shall include an "Admin Dashboard" link for users with admin privileges.
4.	The system shall prevent navigation to authenticated pages after a user logs out.
5.	The system shall support browser history navigation for different views.

🔒 SECURITY REQUIREMENTS
1.	The system shall hash all passwords using bcrypt or an equivalent secure algorithm.
2.	The system shall never store passwords in plain text.
3.	The system shall generate secure JWT tokens for each login session.
4.	The system shall require authentication tokens for all protected API endpoints.
5.	The system shall verify user permissions before allowing community updates or deletions.
6.	The system shall verify user permissions before allowing input updates or deletions.
7.	The system shall allow password reset only through secure, token-based verification.
8.	The system shall prevent unauthorized access to admin functions.
