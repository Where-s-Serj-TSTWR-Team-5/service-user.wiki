This section details the digital ecosystem designed for the HZ Food Forest, illustrating how users interact with the platform to manage plants, earn rewards, and engage with the community.

1. System Architecture
The following high-level overview shows the complete connection between the primary functional hubs: Home, Events, Ranks, and Shop.

![framework](https://github.com/user-attachments/assets/5d422d98-b19e-48ac-acb6-369b49322171)


2. Interactive Flow Explanation
Our prototype uses a "Growth Loop" logic where user actions in one area provide rewards used in another. Below is the detailed breakdown of these interactions based on our wireflow.

Home:
Primary View: Displays a real-time Garden Map showing the physical location of a user's assigned plants.

Health Indicators: Individual plant markers use colour-coded icons to show status.

Status Details: A text summary indicates specific needs, such as "Water: Sufficient, Sunlight: Critical".

Trigger (Green Arrow): Tapping the "Rank: #6" badge at the top right navigates the user directly to the Leaderboard to view competition details.

Events:
Discovery: Users browse Upcoming Events such as "Nature Three Days" or "Gardening Workshops".

Registration Flow:

Step 1: Users view high-level details and XP rewards (e.g., 50 XP).

Step 2: Tapping "View Details" opens an in-depth event page with location and credit info.

Step 3: Tapping "Register Now" adds the event to the "My Registrations" list.

Outcome: Attending these events is a primary way to "Earn XP" and climb the community ranks.

Leaderboard:
Social Competition: The Leaderboard shows a user's standing relative to peers like "Rimmert Green" or "Mike Forest".

Engagement Metrics: The interface highlights the Current Streak (e.g., 28 Days) to encourage daily app usage.

Educational Content: Below the rankings, the "How to Climb the Ranks" section explains that completing daily tasks like watering and pruning maintains the streak.

 The Reward (Shop):
Economy: Users earn coins through consistent plant care and event attendance.

Redemption: The Shop allows users to spend their balance (e.g., 1250 coins) on items like Organic Seed Packs, Premium Trowels, or Coffee Vouchers.

Trigger (Red/Green Arrow Logic):

Green: Clicking "Buy Now" with a sufficient balance triggers a "Confirm Purchase" popup.

Success: A final notification confirms the purchase and updates the user's new coin balance.

3. Navigation Controls
All pages are connected via a persistent Bottom Navigation Bar:

Home: Dashboard and Map.

Events: Discovery and Registration.

Ranks: Leaderboard and Streak tracking.

Shop: Rewards and Gear.
