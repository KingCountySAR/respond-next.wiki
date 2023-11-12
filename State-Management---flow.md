The app has a set of common state (active events and the information contained within them). Using the redux pattern:
- The state is considered to be an immutable object
- There are a set of actions that are recipes for modifying the state
- Reducers consume actions and the current state, and return the new (modified) state.

The shape of objects stored in the state are in src/types. The actions+reducers to modify the state object are in src/lib/state. If this pattern doesn't make sense, you should be able to find articles/videos on the redux pattern.

Frontend and backend code are both running a common set of reducers. If we start with the same state, and apply the same set of actions through the same reducers, we should end up with the same state. This is the basic idea behind plans for a disconnected client. Actions are serializable data objects that can be stored and shared across server/clients. Offline clients can record all the changes to an event as a set of actions, which can be later sent to the server to be replayed. If there are conflicts, it's fairly easy to resolve/prompt the user based on the action object "Fred tried to sign in Bob at 1500, but the server already had him signed in at 1530, which is correct?"

When the client starts, it builds a websocket to the server and downloads the current state. When a user creates a mission/signs in a user, it creates an action object and "dispatches" it to its local redux store, modifying its copy of the state. lib/client/sync sits between the websocket and the redux store. It uses `addAppListener` to subscribe to the redux store, and when it sees an action with the meta.sync flag, it forwards those to the server. The lib/client/sync class also listens for actions coming from the websocket (`handleServerAction`), filters out actions it created (and therefore has already applied), and then dispatches new actions through the redux store.

On the server side, lib/server/stateManager receives actions from clients (via socketManager's `socket.on('reportAction' ...` handler). It runs the action through its copy of the state, and (TODO: makes sure the state remains valid). If it's going to keep the new state, it then:
- stores the action object along with the submitting user to the `history` table
- Applies side effects to the state (such as looking up user tags for new participants)
- Upserts or deletes the activity document from the store.
- Forwards the action to other clients. It first figures out which organizations are affected by the action, then sends to all connect clients that are interested in those organizations. Each organization is a socket.io "room."
