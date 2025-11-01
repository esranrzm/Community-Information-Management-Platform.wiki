# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
* Project: ComHub - A Community-Centered Knowledge and Collaboration Platform

### 1. INTRODUCTION
#### 1.1 Scope
ComHub is a community-centered knowledge and collaboration platform that provides:
- Multi-community spaces for various topics and activities
- Customizable data structures for each community
- Structured contribution system with field-based data entry
- Search and filtering capabilities
- Discussion and interaction features
- AI-powered knowledge summarization
- Role-based access control

The system will be deployed as a web application accessible via modern browsers.
The platform does not include mobile applications in the initial scope.

This SRS covers:
- User authentication and profile management
- Community space creation and management
- Content contribution and searching
- Discussion threads and AI summarization
- Navigation and view management

### 2. OVERALL DESCRIPTION
#### 2.1 Product Functions
Core Functions:
1. User authentication and authorization (login, registration, logout)
2. User profile management (view, edit, delete account)
3. Community space browsing and discovery
4. Community space creation and management
5. Custom data schema definition
6. Structured content submission
7. Field-based search and filtering
8. Discussion threads and comments
9. AI-powered content summarization
10. Role-based access control

#### 2.2 User Classes and Characteristics
##### 2.2.1 Member (Authenticated User)
- Characteristics: Registered account, can join multiple communities
- Use Cases: Contribute entries, participate in discussions, search communities

##### 2.2.2 Space Creator
- Characteristics: Created one or more communities, has management privileges
- Use Cases: Define data schemas, moderate content, manage space

##### 2.2.3 System Administrator
- Characteristics: Full platform access, technical expertise
- Use Cases: Monitor platform health, handle violations, system maintenance

#### 2.3 Assumptions and Dependencies
--------------------------------------------------------------------------------
Assumptions:
- Users have internet connectivity
- Users have modern browsers
- External AI API services remain available
- Cloud infrastructure is maintained and secure
- Users will complete registration with valid information

Dependencies:
- OpenAI API or Hugging Face for summarization
- Cloud hosting provider for deployment
- File storage service for profile photos and documents

### 3. SPECIFIC REQUIREMENTS
#### 3.1 Functional Requirements
##### 3.1.1 User Authentication and Authorization

FR-1.1: User Registration
Description: System must allow new users to create accounts
Input: 
- Email (required, must be valid format)
- Name (required)
- Surname (required)
- Username (required, must be unique)
- Password (required, minimum 6 characters)
- Confirm Password (required, must match password)
- Profession (required)
- Date of Birth (required, valid date format)
- Profile Photo (optional, image file)
- Consent checkbox (required)

Output: 
- Success: User account created, logged in, redirected to main screen
- Failure: Validation errors displayed inline

Validation:
- Email must be valid email format (regex pattern)
- Username must be unique
- Password must be at least 6 characters
- Passwords must match
- All required fields must be filled
- User consent checkbox must be checked
- Date of birth must be valid date
- Profile photo must be image format if provided

Processing: 
- Encrypt password using secure hashing algorithm
- Store user profile in database
- Create user session
- Redirect to main dashboard

FR-1.2: User Login
Description: Registered users must be able to log into the system
Input: Username/email and password
Output: Access to authenticated features or error message
Validation: 
- Username/email exists in system
- Password matches stored hash
Processing:
- Authenticate credentials
- Create user session
- Store authentication token
- Redirect to main dashboard
FR-1.3: User Logout
Description: Authenticated users must be able to log out
Input: Logout button click
Output: Session terminated, redirected to login page
Processing:
- Destroy user session
- Clear authentication tokens
- Clear local storage if applicable

##### 3.1.2 User Profile Management
FR-2.1: View Profile
Description: Users must be able to view their profile information
Display: 
- Profile photo (or default avatar)
- name
 - surname
- Email
- Username
- Profession
- Date of birth

FR-2.2: Edit Profile
Description: Users must be able to edit their profile information
Input:
- Email (can be modified)
- Username (can be modified)
- Profession (can be modified)
- Profile photo (optional, can be changed)


Validation:
- Email must be valid if modified
- Username must be unique if modified
- Photo must be valid image file if uploaded

Processing:
- Update user information in database
- Update profile photo in file storage
- Display success confirmation

FR-2.3: Update Password
Description: Users must be able to change their password
Input:
- Current password
- New password
- Confirm new password

Validation:
- Current password must match existing password
- New password must be at least 6 characters
- New and confirm passwords must match

Processing:
- Verify current password
- Encrypt and store new password
- Display success confirmation

FR-2.4: Delete Account
Description: Users must be able to delete their account permanently
Input: Delete account confirmation
Validation:
- Confirmation prompt displayed
- User must confirm
Processing:
- Remove user data from database
- Remove user contributions (policy decision needed)
- Log out user
- Redirect to login page

##### 3.1.3 Community Space Management
FR-3.1: Search All Communities
Description: System must display all available communities
Display:
- Community cards with title and description
- Search functionality
- Filtered results based on search query
-Infinite scroll

Search Features:
- Search by community title
- Search by description text
- Clear/empty search returns all results

FR-3.2: View My Communities
Description: Members must be able to view communities they created and contributed to
Display:
- Tabs: All / Created by Me / Contributed
- Filter by search query
- All communities: Combined list of created and contributed
- Created by Me: Only communities where user is creator
- Contributed: Only communities where user has contributed

FR-3.3: View Community Details
Priority: High
Status: Implemented (UI)
Description: Users must be able to view detailed information about a community
Display:
- Community title
- Community description
- List of contributions/entries
- Discussion threads
- Summary button (if AI feature implemented)

Navigation:
- Accessible from main screen cards
- Accessible from my communities cards
- Browser back/forward navigation supported

##### 3.1.4 Community Creation
FR-4.1: Create Community
Description: Authenticated users must be able to create new communities
Input:
- Community title (required)
- Community description (required)
- Custom data schema definition (fields and types)

Validation:
- Required fields must be filled


Processing:
- Create community in database
- Assign user as space creator
- Store data schema
- Redirect to community details page

FR-4.2: Define Custom Data Schema
Description: Space creators must be able to define custom data structures
Features:
- Add/remove fields
- Set field requirements (optional/required)
- Field labels and descriptions

##### 3.1.5 Structured Contributions
FR-5.1: Submit Contribution
Description: Members must be able to submit structured contributions
Input: Form based on community's data schema
Validation:
- Required fields must be filled
- Field types must match schema
- Data format validation

Processing:
- Store contribution in database
- Link to community and user
- Update community statistics

FR-5.2: View Contributions
Description: Users must be able to view all contributions in a community
Display:
- List or grid view of contributions
- Filterable by schema fields
- Sortable by date, etc.

##### 3.1.6 Search and Filter
FR-6.1: Search Communities
Description: Users must be able to search for communities
Functionality:
- Text-based search across title and description
- Real-time results as user types
- Partial word matching

FR-6.2: Filter Contributions
Description: Users must be able to filter contributions by field values
Example: Search for "Coats, size M, in Hatay" within Disaster Relief
Features:
- Filter by any schema field
- Multiple filter criteria
- Clear filters option

##### 3.1.7 Discussion and Interaction
FR-7.1: Comment on Contributions
Description: Members must be able to comment on contributions
Input: Comment text
Output: Comment displayed in discussion thread
Features:
- Threaded replies
- Edit/delete own comments

##### 3.1.8 AI-Powered Summarization
FR-8.1: Generate Summary
Description: System must generate summaries of community discussions
Input: "Summarize Discussion" button click
Processing:
- Collect all discussions/contributions
- Call external AI API (OpenAI/Hugging Face)
- Generate coherent summary
- Return summary text
Output: Brief summary of community knowledge

##### 3.1.9 Navigation and Viewing
FR-9.1: Navigation Menu
Description: System must provide consistent navigation
Features:
- Header with app title
- Create Community button (authenticated users)
- User profile dropdown menu
- Links: Profile, My Communities, Logout
- Proper state management during navigation
- Prevention of back navigation to authenticated pages when logged out

#### 3.2 Non-Functional Requirements
##### 3.2.2 Security
NFR-2.1: Password Security
Priority: High
Requirement: Passwords must be hashed using bcrypt or similar (minimum 10 rounds)
Requirement: Passwords never stored in plain text
Requirement: Password reset via secure tokens

NFR-2.2: Session Security
Priority: High
Requirement: Session tokens must be securely generated
Requirement: HTTPS enforced for all communications

##### 3.2.3 Usability
NFR-3.1: User Interface
Priority: High
Requirement: Intuitive and user-friendly interface
Requirement: Consistent design patterns
Requirement: Clear error messages and feedback
Requirement: Loading indicators for async operations

NFR-5.2: API Compatibility
Priority: High
Requirement: RESTful API design
Requirement: JSON data format

NFR-6.3: Error Handling
Priority: High
Requirement: User-friendly error messages

##### 3.2.7 Maintainability
NFR-7.2: Testing
Priority: High
Requirement: Unit tests 

NFR-7.3: Documentation
Priority: Medium
Requirement: API documentation
Requirement: Code documentation
Requirement: Deployment guide
Requirement: Architecture documentation

#### 3.4 System Features
##### 3.4.2 Member Features
Members can:
- Create user accounts
- Log in and log out
- View and edit profiles
- Browse all communities
- Search communities
- View "My Communities"
- Create new communities
- Submit structured contributions
- Participate in discussions
- Use search and filter features

##### 3.4.3 Space Creator Features
Space Creators can:
- All Member features plus:
- Define custom data schemas for their communities
- Moderate content and members
- Manage community settings

##### 3.4.4 System Admin Features
Admins can:
- All Member and Space Creator features plus:
- Monitor platform health and performance
- Handle user violations and moderation
- Manage system-wide settings
- Perform user management operations

=============================================================
### 4. SYSTEM MODELS
#### 4.1 Use Case Scenarios
Use Case 1: User Registration and First Login
Actor: New User
Precondition: User is on login page
Steps:
1. User clicks "Sign Up here!" link
2. System displays registration form
3. User fills in all required information
4. User uploads profile photo (optional)
5. User checks consent checkbox
6. User clicks "Create Account" button
7. System validates all inputs
8. System creates user account
9. System logs in user automatically
10. System redirects to main dashboard
Post-condition: User is authenticated and on main screen

Use Case 2: Community Discovery
Actor: Authenticated Member
Precondition: User is logged in and on main dashboard
Steps:
1. User types search query in search bar
2. System filters community cards in real-time
3. User scrolls through filtered results
4. User clicks on a community card
5. System displays community details page
Post-condition: User is viewing community details

Use Case 3: Create New Community
Actor: Authenticated Member
Precondition: User is logged in
Steps:
1. User clicks "Create Community" button in header
2. System displays community creation form
3. User enters community title and description
4. User defines custom data schema
5. User sets privacy and member settings
6. User submits form
7. System validates and creates community
8. System assigns user as space creator
9. System redirects to community details page
Post-condition: New community created and user is owner

Use Case 4: Profile Management
Actor: Authenticated Member
Precondition: User is logged in
Steps:
1. User clicks profile icon in header
2. System displays dropdown menu
3. User clicks "Profile"
4. System displays profile page
5. User clicks "Edit Profile" button
6. System displays edit profile modal
7. User modifies email, username, profession
8. User changes profile photo
9. User clicks "Save" button
10. System validates and updates profile
11. System displays success message
Post-condition: User profile updated

