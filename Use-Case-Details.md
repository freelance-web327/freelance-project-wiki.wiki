# Title: Admin Dashboard and Moderation
**Actor:** Administrator

**Scenario:**
* The administrator logs into their account and navigates to the admin section. Upon accessing the admin section, the administrator is presented with the Admin Dashboard.
* The administrator views summarized information about user accounts, projects, and reported content.
* Actions such as suspending or banning user accounts can be performed directly from the dashboard.
* Filters and search functionalities are available for efficient navigation.
* Administrators can take necessary actions such as deleting or editing content, or resolving reported issues. Quick links or buttons are provided for efficient handling.
* Administrators receive real-time notifications or alerts for reported content or suspicious activities.
* The administrator accesses analytics and reports on platform usage, user engagement, and performance metrics. Customizable reports, visualizations, and data trends are available to inform decisions for platform improvements and optimizations.
* The administrator interacts with user inquiries or support tickets.
* Administrators check the implementation of payment systems, refund policies, and cancellation policies.

**Exception:**
* If server requests exceed capacity, users may experience delays or timeouts.
* High traffic may lead to server hang and slower response times.
* Users may input incorrect or incomplete information.

**Precondition:**
- The administrator is logged into their account with appropriate permissions.
- The platform is operational and accessible.

**Postcondition:**
- **Successful:**
  - User actions result in successful management of user accounts, reported content, support requests, and policy implementation.
  - The platform maintains integrity, compliance with community guidelines, and provides a safe and satisfactory experience for users.
- **Unsuccessful:**
  - The administrator encounters errors or issues while attempting to manage tasks through the Admin Dashboard.
  - Error messages are displayed, prompting the administrator to retry or seek assistance from technical support.
- **Exception:**
  - The administrator may be unable to perform certain actions such as suspending user accounts or resolving reported content.
  - Functionality related to analytics, reports, or user engagement may be temporarily unavailable.
  - The platform's integrity and user experience may be compromised until the issue is resolved.



# Title: Project Collaboration Tool (Chat System)
**Actor:** User (Client and Freelancer)

**Scenario:**
* The user accesses the chat system within the platform interface.
* The user engages in real-time messaging with project collaborators.
* The user uploads and shares multimedia files within chat conversations.
* Various file formats and sizes are supported, ensuring easy exchange of documents, images, and other files among project collaborators.
* Files are securely stored and accessible only to authorized participants, maintaining privacy and security.
* The user utilizes search functionality within the chat system.
* Users can search for keywords or phrases within individual chat threads or across all conversations, with clear and organized search results.


**Precondition:**
- Users have access to the platform and are logged into their accounts.
- The chat system is operational and accessible within the platform interface.
- Users have project collaborators registered on the platform with whom they wish to communicate.

**Postcondition:**
- **Successful:**
  - Users engage in real-time communication with project collaborators, facilitating effective collaboration.
  - Multimedia files are seamlessly shared within chat conversations, enabling the exchange of various content formats.
  - The chat system supports multiple file formats and sizes, ensuring versatility in file sharing.
  - Uploaded files are securely stored and accessible only to authorized participants, maintaining privacy and security.
  - The search functionality allows users to efficiently locate specific messages or files within chat threads or across conversations.
  - Clear and organized search results aid users in quickly finding relevant information.
- **Unsuccessful Execution:**
  - Users may experience delays or interruptions in message delivery due to excessive server load.

- **Exception:**
  -  In the event of excessive server load, users may experience delays or interruptions in message delivery.
  -  Users may face compatibility issues with certain devices or browsers.
  -  No database connection.
  -  Technical failures or system errors may lead to the loss of chat messages or uploaded files.
  -  Maintenance activities may temporarily render the chat system inaccessible, impacting users' ability to communicate in real-time.

**Exception:**
- In the event of excessive server load, users may experience delays or interruptions in message delivery.
- No Database Connection


# Title: Rating, Review, Ban System and Skill Verification and Certification
**Actor:** Client and Freelancer

**Scenario:**
- The user creates an account on the website, providing necessary information such as name, contact details, and professional background.
- Client rates the freelancer accordingly in the rating option given by the website.
- The administrator detects a user engaging in behavior that violates the platform's terms of service or community guidelines. This could include abusive language, harassment, spamming, or other prohibited activities.
- Based on the severity of the violation and the platform's policies, the administrator decides to issue a ban against the user.
- The user declares the skills they wish to have verified and certified.
- The user submits evidence to support their skill claims.

**Precondition:**
- The user must have access to the project details or information necessary to make an informed rating decision.
- The project being rated is visible and accessible to the client.
- The users must have accepted the terms of service agreement before they can access the platform.
- Implement a warning or notification system to inform users of potential violations and give them an opportunity to correct their behavior before facing more severe consequences.
- Users must complete the registration process and provide accurate information to create a profile that includes their personal details, educational background, work experience, and any other relevant information related to their skills and qualifications.
- Define and document the skill categories and criteria for verification, ensuring clarity and consistency in assessing users' proficiency levels.

**Post-condition:**     
1. **Successful:** Request has been successfully submitted.
2. **Unsuccessful:** Shows an error message and informs to resubmit the request.
3. **Exception:** An unauthorized user attempts to access the rating functionality of the platform, either intentionally or accidentally and stays on the same page.

**Exception:**
- The platform experiences technical issues, such as server downtime or network errors, preventing the user from submitting their rating.
- The client attempts to provide a rating outside of the predefined range or format, such as entering text instead of selecting a star rating.
- The ban system mistakenly identifies a user's behavior as a violation when it is not.
- A user repeatedly submits frivolous appeals in an attempt to circumvent the ban system or harass administrators.
- Technical errors or glitches in the system result in unintended bans or failure to properly enforce bans.
- The user submits evidence for skill verification, but it is incomplete or insufficient to assess their proficiency in the declared skills.
- No database connection.

# Title: Data Analytics and Insights
**Actors:** Client, Freelancer

**Scenario:**
1. The client or freelancer accesses the data analytics section within the platform interface.
2. The client or freelancer selects the desired data source or dataset for analysis.
3. The client or freelancer visualizes the analyzed data using charts, graphs, and dashboards for better understanding.
4. Based on the insights gained, the client or freelancer makes informed decisions.

**Precondition:**
- The client or freelancer has access to the platform and is logged into their account with appropriate permissions.
- Relevant data sources or datasets required for analysis are accessible within the platform interface.
- The platform provides tools and functionalities for analyzing data and visualization.

**Postcondition:**
- **Successful:**
  - The client or freelancer successfully analyzes the data and derives meaningful insights to support decision-making processes.
  - Insights generated contribute to improving business performance, optimizing processes, and driving innovation.
- **Unsuccessful:**
  - Challenges or limitations encountered during the analysis process may result in incomplete or inconclusive insights.

**Exception:**
- In case of technical constraints or data quality issues, the analysis may be interrupted, leading to incomplete insights.
- If the dataset is incomplete or contains inaccuracies, it may hinder the analysis process and impact the quality of insights derived.

**Exception:**
- No database connection.
- In the event of excessive server load, users may experience delays.

# Title: Process Payment for Completed Work
**Actor:** User

**Scenario:**
- The client will review the submitted work. If they are satisfied with the result, the payment will be initiated.
- The platform will verify the request and fund of escrow or the client's account. Then, the payment process.
- The platform deducts the platform fee.
- Then, the platform will check whether the freelancer’s payment method is valid. After confirmation, the funds will be transferred to the freelancer’s account.
- Both the client and freelancer will receive a confirmation message detailing the transaction.
- The system will record the payment-related details.

**Preconditions:**
- Freelancer and client must have registered active accounts on the platform.
- Freelancer or client must post or accept the task first and agree on the terms of the website.
- The freelancer has completed the work and submitted it successfully.
- The client has reviewed the task and is satisfied with the service.

**Postconditions:**
- **Successful Payment:**
  - The escrow hold amount is released as the task is completed.
  - Successful completion notification has been sent.
- **Failed payment for some server-related issue:** The re-payment message is shown.



# Title: Advanced Search
**Actor:** User

**Scenario:**
- The user logs into their account and searches for their desired feature from the platform navigation bar on top.
- The user can search for specific requirements such as skills, experience, location, hourly rate, etc.
- Then the user will click the search button.
- The platform will retrieve the relevant results.
- The search query has been processed successfully.
- The user can apply an additional filter to shortlist the search result, and the user can view the profile of the user by clicking the result.
- The user can save the search keyword for future searches also.

**Preconditions:**
- Users must be active and registered on the platform.
- The platform must have data to show as the search requirement.
- The advanced search feature must show in the interface.

**Postconditions:**
- Users receive search results as they want.
- The user getting the wrong suggestion because of some error.
- The user has the option to directly contact the client from the search result.

# Title: Project Listing and Bidding
**Actor:** User (Client & Freelancer)

**Scenario:**
- The user logs into their account and goes to the project creation section.
- They fill in project details such as project title, description, budget, and deadline.
- They can also add mood boards, reference files, or wireframes.
- If they plan to create similar projects in the future, they can save templates for quicker posting.

**Exception:**
- If the internet connection is lost, a message prompts the client to reconnect.
- If the user exceeds the input limit, they're prompted to shorten their text.
- If an unexpected error occurs, like server issues, an error message appears, advising the client to refresh.

**Precondition:**
- The user must have an account on the Freelancing Marketplace WebApp.
- They need to be logged in to create a project.
- A stable internet connection is necessary.
- Having project details ready beforehand is recommended.
- The user must have deposited the money after posting the project.

**Postcondition:**
- **Successful:**
  - After creating the project, all project details are shown on the platform, including descriptions, budgets, deadlines, and any attached files. The user can then review and post the project for freelancers to bid on.
- **Unsuccessful:**
  - If there's an error, the system displays a message and advises the client to try again. The data entered by the user is saved, so they can continue once the issue is fixed.
- **Exception:**
  - If the server experiences a heavy load, there may be delays in processing the project creation request. In such cases, the user is informed about the delay and advised to try again later.


# Title: Customized Project Proposals
**Actor:** User (Client & Freelancer)

**Scenario:**
- The user logs into their account and accesses their profile settings.
- They set their preferred project rates and minimum budget, upload past work samples, and set up an availability calendar. (For freelancers, this involves customizing project proposals. For clients, this involves listing projects for bidding, accessing proposal viewing history, offering feedback, and saving proposals.)

**Exception:**
- If errors occur during the update process, the system prompts the user to correct them.
- If the user's session expires due to inactivity, they are redirected to the login page before accessing profile settings to ensure account security.
- If the upload process fails, the system retains the user's previous portfolio content and prompts them to retry.
- If errors or conflicts arise during the calendar setup, the system provides feedback and prompts the user to review and correct any issues.

**Precondition:**
- The user must have an account on the Freelancing Marketplace WebApp and be logged in.
- A stable internet connection is necessary.
- For clients, depositing funds after posting the project is required.

**Postcondition:**
- **Successful:**
  - After updating their profile settings or listing a project, all details are reflected on the platform. For freelancers, customized project proposals are created. For clients, projects are listed for bidding, proposal viewing history is accessible, feedback can be provided, and proposals can be saved.
- **Unsuccessful:**
  - If an error occurs, the system displays a message and advises the user to try again. The entered data is saved for future editing.
- **Exception:**
  - If the server experiences a heavy load, there may be delays in processing the profile update request. In such cases, the user is informed about the delay and advised to try again later.
