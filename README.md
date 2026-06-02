# Brighterly · Tutor + Student Platform Demo

Clickable prototype of the new student platform + tutor assessments workspace.

**Live URLs:**
- 🦊 Student platform → `index.html`
- 👩‍🏫 Tutor platform → `index-tutor.html`

Both pages share a `BroadcastChannel('brighterly-demo')` connection — open them in two tabs of the same browser and they sync in real time (acts as a stand-in for WebSocket).

## Demo flow

1. Open the **tutor** URL — splash → roster → click Liam → Kid Drawer
2. Click **🎥 Open lesson room** in the drawer header
3. Open the **student** URL in a second tab — pick Liam → enter PIN (any 4 digits, or "skip →") → land in Kid Hub
4. In tutor tab, click **🔔 Ping student to join** — modal pops up on student tab
5. Student clicks **Join lesson** → lands in lesson room (waiting state)
6. In tutor tab, click **🎯 Launch activity** → pick Number Sense → Launch
7. Student answers the 5 questions; tutor's mirror + telemetry update live
8. When student finishes, tutor is auto-routed to Kid Drawer → Assessments tab where the completion sits with a pulsing **Ready to grade** badge
9. Click **Grade now →** → grading workspace with kid's real answers → Save → Mastery → Plan

Single-tab mode also works — the tutor side falls back to a scripted student animation if no student tab is connected.
