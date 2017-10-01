## User Notification Via Pokes
- If we want live poke notifications, then we will probably need to implement Socket.IO. Otherwise we could attach a special header on our responses in the API so when a user gets a notification or some sort of alert, the angular front end can look for the special header, and call the api and get the information about the notification. 

- This would probably take an hour or so of learning testing, then actual implementation would be 2 hours.

- **Total Time: 3 Hours**

## Social Account Linking
- Create a new relational table with users to store user social media information, and use nodeJS orm to utilize relationship

- Addition/Editing of Social Media Via API and Frontend

- **Total Time: 1.5 Hours**

## User Connections
- See all users you poked or poked you.

- Gather data from poke table and aggregate all user interaction for a specific user

- Display data on frontend on new page

- **Total Time: 2 hours**