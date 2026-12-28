# Middle Mismanagement

A top-down pixel office for T3 Code. You’re the tiny tyrant in the red tie. Every thread has an employee, every employee has a computer, and the office runs on real thread activity.

[Try the interaction sketch](office.html). It uses six fictional threads. Click a desk or walk with WASD, press E to inspect, then choose **Open full thread**. Esc takes you back one step. Space slams the desk and B barks an order. The sketch has no connection to T3 and sends nothing.

## The first minute

You enter Engineering. Three people are typing. A yellow question mark bobs over Search UI. Build tests has a red lamp. Walk over to Search UI and its desk label expands to show the pending question. Press E. The camera pushes into the CRT until you can read “Should search include archived threads?” Choose **Open full thread** and answer using the actual T3 question controls. As the camera pulls back, the question mark disappears when T3 reports the change. The employee starts typing again.

Across the aisle, Build tests has a failed assertion on screen. Slam the desk. The employee jumps, their coffee sloshes, and the boss yells “I wanted this green yesterday!” The test is still red. Give them a real order through the composer, then stroll away while they work.

## How the room works

- **At a distance** you see a short thread title, a status symbol, and character animation. Keep the desk in place when activity changes. Give each employee a consistent silhouette, hair, and outfit.
- **At arm’s length** show the full title, project, current status, and latest available public activity, such as a tool name and filename. If the last event is old, label it as the last update. Never invent current work. Walking past a desk preserves unread state.
- **At the monitor** show the actual question, latest assistant text, tool result, or error in readable, selectable type. Keep this close-up read-only and preserve unread state. **Open full thread** takes you to that employee’s T3 conversation, including diffs, terminals, and the composer. Back returns to the same monitor, then the same chair.
- **Play the cartoon tyrant.** Space rattles the desk and sends the intern airborne. B barks a ridiculous demand and makes the intern flinch. With reduced motion, show the line and a startled expression without camera shake. Floor controls only work on the floor. Keep these effects local, with no access to chat drafts, command dispatch, or approval controls.
- **Give real orders** from the full thread. Only instructions you type and explicitly submit reach the agent. Keep the recipient visible. Never insert a catchphrase, hidden roleplay prompt, or status request. Keep T3’s usual queue, steering, interruption, and approval controls separate from the game.
- **Hire** at an empty workstation using T3’s new-thread flow for that project. The employee arrives once the thread exists. No simulated deadlines, morale penalties, or forced waiting.
- **Get around quickly** with click-to-visit, a next-request shortcut, and a searchable staff directory. Walking is optional. Keep standard T3 accessible from every room.

## Reading the floor

| T3 reports | What the player sees |
| --- | --- |
| Preparing or queued | Boot screen and an explicit status label |
| Running | Typing hands, moving terminal lines, and a green play symbol |
| Waiting on another thread | Hourglass and a glance toward the other desk when known |
| Question, guest request, or approval | Raised hand with a distinct question mark, envelope, or lock |
| Failed or usage limited | Red exclamation or quota clock with the actual error available up close |
| Ready | Coffee break, plus a paper on the desk for an unread result |
| Disconnected | Frozen gray screen with a disconnected indicator and last known update |

Start with one room per project and six seats per room. Add adjacent rooms for overflow. Key seats by environment and thread ID, keep them stable across updates and reloads, and never move an occupied desk because the sidebar sorted itself. Use a directory for older settled or snoozed threads, bringing them back into view on selection or a new request. Keep archives out of active seating. Surface off-floor requests with a count and a direct jump. Later, give child threads folding chairs beside their lead and a direct route to their own monitors.

## Build order

1. **Check the host.** Load the kit’s unchanged build in the target desktop and open a live thread. The kit now pins `1be7e267b443`, which includes the desktop picker. Verify the host’s accepted input and frontend compatibility. Use the extracted directory containing index.html for a directory picker. Resolve a version mismatch before writing patches.
2. **Prove one real desk.** Add an opt-in Office view under the web app’s chat layout. Read the same thread summaries as the sidebar. Let one workstation reflect a running thread, zoom in to read its latest activity, and open the existing thread view to reply. Restore position on return. Verify with a real question and a real failure.
3. **Make the floor playable.** Add six persistent seats, original sprites, keyboard movement, collision, pointer travel, and local reactions. Use Canvas 2D for the room and React for text, controls, and focus. Provide keyboard selection, reduced motion, and a text directory. Scope movement keys to the floor, including when switching back from a terminal.
4. **Make it useful at scale.** Add room navigation, the request queue, hiring, and a seamless transition from monitor to the existing chat controls. Test empty projects, colliding thread IDs across environments, archived desks, reconnects, and a busy project with 100 threads.

## Integration notes

The kit builds patches against the pinned web app. Keep the office in that frontend and use the existing session. Start from `useQuietThreadShells` and the sidebar’s project and visibility rules. Reuse `resolveThreadListStatus` and `hasUnseenCompletion` from the client runtime. Check runtime detail before showing typing since the sidebar groups several states under working.

Use the scoped thread reference throughout. Load detail for the inspected employee only, following the existing thread subscription lifecycle. A quiet projection can be absent. Show loading, unavailable, or stale states honestly. Release the detail view on exit. Use T3’s thread route and composer for the first playable version. Validate visit tracking, draft preservation, permissions, and shortcut handling across both navigation steps.

Save only local presentation state such as seats and camera position. Keep real messages, credentials, and tool output out of the game’s saved state. Package through the kit’s existing patch workflow. No new backend or per-desk model calls are needed.

**First milestone passes when** you can spot a blocked employee, find out why, send one reply to the right thread, and watch them resume from across the room. Typing spaces and B in the composer never triggers a gag. Slamming and barking leave drafts untouched and send zero messages. Leaving the office preserves the ordinary coding workflow.
