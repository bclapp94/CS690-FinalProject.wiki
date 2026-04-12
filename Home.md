### Assigned Scenario
Scenario: A Day in the Life of Ahmed


Morning 


Ahmed glances at the community board in his apartment lobby. A few notices are pinned up—one about a bake sale, another for a lost dog, and a flyer about a neighborhood cleanup. “It’s hard to keep track of everything going on,” he thinks, wishing there was a better way to stay informed. 


Late Morning 


While out for a walk, Ahmed sees a neighbor fixing their fence and stops to chat. They mention needing help painting their shed this weekend. Ahmed offers to lend a hand, but by the time he gets home, he realizes he’s already made plans for that day. “If I had a way to organize my commitments, I wouldn’t double-book myself,” he mutters. 


Lunch 


During lunch, Ahmed recalls a conversation with another neighbor about setting up a carpool for school drop-offs. “That would be great,” he thinks, “but how do we coordinate schedules and decide who drives when?” 


Afternoon 

Back home, Ahmed receives a message from the apartment manager about water maintenance scheduled for the next day. “I should share this with the other residents,” he thinks, but he doesn’t know the best way to spread the word efficiently. 


Evening 


As Ahmed reflects on his day, he realizes how much potential his neighborhood has for collaboration and support. “If we had a way to connect and organize these ideas, we could accomplish so much more together,” he resolves. 


### Business Requirement
The software must be the go to tool for neighborhood planning, engagement and management.

### Use Cases
UC1: Post an Announcement
* [FR1.1](https://github.com/bclapp94/CS690-FinalProject/issues/1) (High): Users shall create an announcement with a title and description.
* [FR1.2](https://github.com/bclapp94/CS690-FinalProject/issues/2) (Low): Options exist for categorizing announcements (alert, lost & found, etc.).
* NFR1.1 (High): Announcement creation should complete within 2 seconds.

UC2: View Neighborhood Events
* [FR2.1](https://github.com/bclapp94/CS690-FinalProject/issues/3) (High): All events shall be displayed in order of the date and time.
* [FR2.2](https://github.com/bclapp94/CS690-FinalProject/issues/4) (Medium): Users shall be able to save events to their personal calendar.

UC3: Manage Personal Commitments
* [FR3.1](https://github.com/bclapp94/CS690-FinalProject/issues/5) (High): Users shall add personal events to their calendar.
* [FR3.2](https://github.com/bclapp94/CS690-FinalProject/issues/6) (High): Scheduling conflicts must be detected and warn users.
* NFR3.1 (High): Conflicts shall be alerted within 1 second of the event creation.

UC4: Coordinate Group Activities
* [FR4.1](https://github.com/bclapp94/CS690-FinalProject/issues/7) (High): Users shall create group activities with time slots.
* [FR4.2](https://github.com/bclapp94/CS690-FinalProject/issues/8) (High): Participants shall sign up for activities.
* [FR4.3](https://github.com/bclapp94/CS690-FinalProject/issues/9) (Low): The system shall send reminders for upcoming activities.
* NFR4.1 (High): Simultaneous sign-ups shall not have data conflicts.

UC5: Send Management Alerts
* [FR5.1](https://github.com/bclapp94/CS690-FinalProject/issues/10) (High): Authorized users shall send alerts to residents.
* [FR5.2](https://github.com/bclapp94/CS690-FinalProject/issues/11) (Medium): Alerts shall be visually distinct from other notifications.
* NFR5.1 (High): Alerts shall be delivered within 5 seconds of posting.

Note: Any requirements labeled with (High) are the backbone to this program being successful, following closely to what the client requested. Any of the others add useful functionality that will improve the overall user experience, but those can be added in future updates. For now, focusing solely on the core features is a must.

### Constraints
* The UI will be console-based.
* You have to use the latest version of dotnet.

### Prototype
<img width="515" height="538" alt="image" src="https://github.com/user-attachments/assets/9b653581-6ab8-41df-9613-b4346c8495ee" />


