## System Testing

System tests are executed to verify that the Food Forest application works correctly as a complete system.

Unlike smoke tests, system tests validate full user workflows across the frontend and backend using real data and API communication.

System tests are executed locally before a release is considered stable and pull request is created.

---

### System Test Environment
- Backend services running locally
- API Gateway running locally
- Frontend application running locally
- Test user accounts

---

### System Test Scenarios

1. User Authentication
- User can log in successfully
- Authenticated requests are authorized correctly

2. Events Functionality
- User can view all upcoming events
- User can search for events
- User can register and deregister for an event
- Green Office members can create, edit, and delete events
- Attendee lists are displayed correctly

3. Rewards Functionality
- User earns points for activities
- User can view available rewards
- User can redeem rewards if enough points are available
- System prevents redemption if points are insufficient

4. Plants Functionality
- User can view plant information
- Plant status is displayed correctly
- Ownership history is visible
- User is able to water their plants

---

### Result
All system test scenarios executed successfully.

The application functions correctly as a complete system and is considered stable for release.
