# Project Requirements for Identify-App

1. **User Management**  
   1.1. Registration/Login:  
        Implement user authentication to allow users to register and log in securely.  
   1.2. User Profiles:  
        Enable users to create profiles displaying their posts, comments, total upvotes, biography, and profile picture.  
   1.3. Account Deletion:  
        Allow users to delete their accounts; however, their posts should remain if they have comments.  
   1.4. Guest Browsing:  
        All content, including posts, comments, profiles, and tags, should be fully browsable by users who are not logged in.

2. **Content Interaction**  
   2.1. Posts and Comments:  
        Facilitate users in creating posts and comments, with the ability to reply to comments, supporting threaded discussions.  
   2.2. Upvotes/Downvotes:  
        Incorporate a system for users to upvote or downvote posts and comments.  
   2.3. Anonymous Posting (Optional):  
        Provide an option for users to post content anonymously.

3. **Content Organization**  
   3.1. Tags on Posts:  
        Allow tagging of posts based on object domains, ensuring the platform focuses solely on human-made objects.  
   3.2. Tags on Comments:  
        Enable tags such as 'question,' 'hint,' or 'expert answer' on comments to categorize them effectively.

4. **Content Discovery**  
   4.1. For You Page:  
        Develop a personalized feed that recommends posts based on user interests and interactions.  
   4.2. Advanced Search:  
        Implement a robust search functionality that allows queries like "metal objects under 1kg and 10cm long."

5. **Moderation and Administration**  
   5.1. Moderation System:  
        Establish a system where moderators can manage content, including changing the status of posts.  
   5.2. Admin Report System:  
        Create a reporting mechanism for users to flag content, with administrative options to ban users if necessary.

6. **User Engagement and Incentives**  
   6.1. Contribution Incentives:  
        Introduce badges, ranks, and a reputation system to incentivize user participation and quality contributions.

7. **Direct Messaging (Optional)**  
   7.1. Direct Messages:  
        Provide functionality for users to send private messages to each other.

8. **Technical Specifications**  
   8.1. Backend:  
        Develop the backend using either Java Spring or Python Django.  
   8.2. Database:  
        Utilize PostgreSQL or MySQL for database management.  
   8.3. Frontend:  
        No specific limitations; choose the most suitable technology for the frontend development.

---

### **Additional Notes**
- Content browsing should not require user authentication. All content, including advanced search results, posts, comments, and profiles, should be visible to guests. Interaction features (posting, upvoting, messaging) should still require login.
- Ensure sensitive or private details (like email or direct messages) are not exposed to non-logged-in users.
