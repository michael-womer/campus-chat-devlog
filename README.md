# CampusChat Devlog
*Authored by: Michael Womer and David Calamaro*
## Intro
We're beginning development on CampusChat, a peer-to-peer, randomly pairing video chat website that uses university login to pair students with others at their college.

Neither of us have ever built anything with live features, so we expect to learn a lot.  This Devlog will be used to keep track of our thinking, processes, and progress throughout development.

App code can be found here:
https://github.com/michael-womer/campus-chat

### 1/28/2026
*Michael:*
#### Backend Architecture 
Today I worked on feeling out the architecture for our app's backend.  My initial understanding was that we need something called a "signaling server" to use WebRTC, but I wasn't familiar with how that would work, let alone be implemented.  After some research, here's what I gathered:

* The point of the server is to track the state of all clients.  It's not used for actual data transfer, as that's peer-to-peer via WebRTC
*  It should use WebSocket instead of HTTP, because we want very fast updates to user states (again not their video/audio stream, but things like whether they're idle on the page, searching for a pair, or just pressed disconnect).  In particular, I learned sending an HTTP request on page close is tricky, but with WebSocket it's trivial. This is very important for us because our app should immediately start searching for a new client if one closes the page.
* A signaling server can be very lightweight, especially if we opt for NodeJS.  We initially opted for Spring Boot due to familiarity, but the reduction of complexity might be worth our unfamiliarity.

Things that still need clarification:
* How our proposed university authentication system will play into the signaling server.  Right now it makes the most sense for that to be a separate layer altogether, but this could be an inferior approach.
* How clients from separate universities will be separated.  What first popped into my head is to procedurally generate one very small (like EC2 micro small) signaling server per university, and then have a gateway that directs the client to the right server based on their auth credentials.  But this might be overly complex if one server can manage to avoid such collisions, which brought me to:
* What data structure should be used to keep track of the main server state?  A queue makes the most sense, but it might not be good for avoiding collisions; it would be best at popping the first two clients off together, but those clients might go to a different school.  A map from school->client queue could avoid this problem and solve the issue of the last bullet point.  Will also look into Redis, as that might be applicable here.
* Our final decision on whether to use NodeJS or Spring

#### React Framework Choice
We chose to use vanilla React via Vite.  NextJS was the alternative that we weighed the most, but our app has no need for server side rendering and doesn't have any routing needs.  Vanilla was a straightforward choice here.  

#### Miscellaneous
We did a few housekeeping tasks today, like setting up the GitHub repo with a blank React project .  David produced some rough outlines of what the UI will look like.

