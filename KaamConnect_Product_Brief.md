# KAAMCONNECT --- Product Brief & Build Specification

**Version:** 2.0\
**Date:** 29 November 2026\
**Product:** KaamConnect\
**Tagline:** Every worker heard. Every instruction understood. Every
site connected.\
**Initial format:** Mobile-first web application for Chrome on Android\
**Primary demo location:** Hyderabad, India

------------------------------------------------------------------------

## 1. Executive summary

KaamConnect is a voice-first communication and daily site-reporting
application for Indian construction sites. It connects supervisors and
site engineers with migrant workers who speak different languages and
may have limited reading and writing ability.

The product is not a generic translation app. It is a practical
communication workflow that turns spoken instructions, clarifications,
safety acknowledgements and daily worker updates into traceable site
operations.

The first demonstrable workflow uses:

-   **Ramesh:** Telugu-speaking supervisor in Hyderabad.
-   **Bikash:** Bengali-speaking plastering worker.

The product must make the worker experience audio-led and nearly
literacy-free. The supervisor experience can be text-rich, because
supervisors and engineers can read.

## 2. Product principles

1.  **Voice before text:** Workers should be able to complete core tasks
    without reading or typing.
2.  **One action at a time:** Use one large hold-to-talk control and
    simple confirmation actions.
3.  **People, not menus:** Use large worker photographs for selecting
    recipients.
4.  **Speak every instruction:** Every worker-facing screen and state
    should provide spoken guidance in the worker's chosen language.
5.  **Never guess critical data:** Numbers, quantities, units, deadlines
    and safety instructions require confidence checks and read-back.
6.  **Preserve evidence:** Retain original audio, source transcript,
    translated text, confidence and delivery/acknowledgement events.
7.  **Design for noisy sites:** Expect machinery noise, regional
    accents, code-switching and intermittent connectivity.
8.  **Be honest about status:** Distinguish queued, delivered, played,
    replied to and confirmed.
9.  **Demo must be deterministic:** Every key workflow must run in
    simulated mode without external credentials or a network connection.
10. **Production boundaries must be visible:** Local-only demo storage
    and browser speech APIs are not a substitute for secure production
    identity, cloud sync or validated speech services.

## 3. Users and language model

### Supervisor / site engineer

Can read and speak. Initial languages:

-   Telugu
-   Tamil
-   Malayalam
-   Hindi
-   English

Supervisor capabilities:

-   Select a worker using a large photo and name.
-   Record and send instructions.
-   See their own transcript.
-   See an English back-translation.
-   Review the worker-language translation.
-   Play the original audio.
-   Receive worker questions and hear/play original voice notes.
-   Reply by voice or text.
-   Send safety instructions and monitor acknowledgements.
-   Review daily reports in Telugu by default, with an English toggle.
-   See blockers, quantities, materials, pending work and safety status.

### Worker

Initial worker-language choices:

-   Bengali
-   Assamese
-   Odia
-   Hindi
-   Manipuri

Worker experience requirements:

-   Never require typing.
-   Never require reading to complete a task.
-   Use large human photographs and large touch targets.
-   Use one large hold-to-talk microphone.
-   Use a green tick for Yes / Confirm.
-   Use a red cross for No / Reject / Not correct.
-   Language buttons must display their own language names in their own
    scripts where practical, for example বাংলা, অসমীয়া, ଓଡ଼ିଆ, हिन्दी,
    মণিপুরী.
-   Every screen must speak its instruction aloud.
-   Provide a large replay button for every received voice instruction.
-   Provide a pulsing ring while recording.
-   Show a clock / queued state while waiting for network.
-   Show a tick when delivered.
-   Use icons and spoken prompts rather than text-heavy navigation.

Do not infer literacy, identity, ethnicity or ability from a person's
photo. Photos are simply visual selection aids.

## 4. Primary end-to-end demo story

### Flow A --- Supervisor sends an instruction

1.  Ramesh opens the supervisor side.
2.  He sees worker cards with large photos. The demo worker is Bikash,
    Bengali-speaking, plastering team.
3.  Ramesh taps Bikash's photo.
4.  Ramesh holds the microphone and speaks in Telugu:\
    **"Finish the brickwork on the east side before lunch."**
5.  Show the source transcript in Telugu.
6.  Show an English back-translation so Ramesh can verify the meaning.
7.  Show the Bengali translation that will be played to Bikash.
8.  Ramesh taps **Send**.
9.  Bikash's worker screen chimes and plays the instruction in Bengali.
10. Show a very large replay button.
11. Message state changes through queued / delivered / played.

The demo must preserve the exact intended meaning. Do not silently alter
the work type, location or deadline.

### Flow B --- Worker asks a clarification

1.  Bikash holds the microphone and asks in Bengali:\
    **"Do we have to finish the whole wall today?"**
2.  Ramesh receives the original audio and a Telugu rendering.
3.  Ramesh replies:\
    **"No, just the east side today, the rest tomorrow."**
4.  Bikash hears the reply in Bengali.
5.  Conversation history shows delivered, played and replied states.

### Flow C --- Safety instruction and confirmation

1.  Ramesh says:\
    **"Wear your safety belt before you climb the scaffolding."**
2.  The message is marked as a safety instruction and shown with a
    prominent red shield.
3.  Bikash hears it in Bengali.
4.  The green confirmation tick remains disabled until the complete
    safety message has played.
5.  After playback, Bikash can tap the green tick or say yes.
6.  Ramesh sees **Confirmed**.
7.  If not confirmed within 10 minutes, the message becomes red /
    overdue and the supervisor gets a resend action.
8.  Keep the original audio and a timestamped acknowledgement event.

The demo clock can be accelerated, but the interface must label
accelerated demo timing. Production timing must use actual elapsed time
and server-authoritative timestamps.

### Flow D --- Evening daily report

1.  Bikash opens the report action.
2.  The app speaks in Bengali:\
    **"What work did you do today? Tell me everything."**
3.  Bikash says:\
    **"We did 200 square feet of plastering, used 15 bags of cement, and
    we need 10 more bags tomorrow."**
4.  The app extracts:
    -   Activity: plastering
    -   Quantity completed: 200
    -   Unit: square feet
    -   Cement consumed: 15 bags
    -   Cement required tomorrow: 10 bags
5.  The app asks only missing questions, one at a time:
    -   "Is any work still pending?"
    -   "Did you have any problems today?"
6.  Bikash adds:\
    **"Sand is almost finished. If it doesn't come by tomorrow morning,
    work will stop."**
7.  Save this as a blocker with high operational urgency, not as a
    generic note.
8.  Before saving, read the complete report back in Bengali:\
    **"You did 200 square feet of plastering, used 15 bags of cement,
    need 10 bags tomorrow, and sand is running out. Is that right?"**
9.  If Bikash says yes, save and speak: **"Report sent."**
10. If Bikash says no, ask which part is wrong and allow him to
    re-record only that part. Do not make him repeat the entire report.

### Flow E --- Supervisor dashboard

Ramesh opens the dashboard. The default report language is Telugu, with
an English toggle.

Show:

1.  **Red blocker banner at the top:** sand shortage may stop work
    tomorrow morning.
2.  One report card per worker.
3.  Work completed, quantity and unit.
4.  Materials consumed.
5.  Pending work.
6.  Tomorrow's material requirements.
7.  A total of tomorrow's materials across all workers, grouped by
    material and unit.
8.  A safety panel showing each safety instruction and who has
    confirmed, who has not, and when it was acknowledged.
9.  Original audio, source transcript and translation must be accessible
    from the report detail.

## 5. Noise, accent, ambiguity and confidence handling

This is a core safety and trust requirement.

### Confidence policy

The LLM must return a confidence score for every extracted field, not
just one overall score.

For any critical field below **0.75 confidence**:

-   Ask the worker to repeat only that field.
-   Ask in the worker's selected language.
-   Do not guess or fill in a plausible value.
-   Do not silently convert units.
-   Do not save a low-confidence number as verified.

Example: if machinery noise obscures the cement count, ask in Bengali:

**"How many bags of cement? Please say it again."**

### Two failed attempts

After two unsuccessful attempts for the same field:

-   Preserve both audio attempts.
-   Mark that field `unclear`.
-   Flag it amber on the supervisor dashboard.
-   Continue collecting other fields.
-   Never block the entire report because one field is unclear.

### Empty or noisy audio

If recording is empty or only noise:

-   Speak: **"I couldn't hear you, please say it again."**
-   Keep the user in the same workflow.
-   Do not show a technical error page.

### Mixed-language speech

Support code-switching such as Bengali + Hindi + English in one
utterance. Preserve common site terms such as "cement" where that is the
natural local usage. Do not force every borrowed technical word into an
unnatural translation.

### Translation confidence

If translation confidence is low or the source phrase is ambiguous:

-   Add an amber **Check translation** tag for the supervisor.
-   Show source transcript, translated text and original audio together.
-   Require supervisor review before sending safety-critical or
    materially ambiguous instructions.

### Number read-back

Every number must be read back before saving or sending, including
numbers spoken by supervisors.

For instructions, read back dates, times, floors, dimensions and
quantities. For reports, read back work quantities, material counts and
units.

## 6. Status model

Use distinct, timestamped states:

-   `draft`
-   `processing`
-   `needs_clarification`
-   `queued_offline`
-   `sent`
-   `delivered`
-   `played`
-   `replied`
-   `confirmed`
-   `failed`
-   `unclear`
-   `overdue`

Do not use "delivered" to mean "played" or "confirmed".

A message may be delivered but not played. A safety message may be
played but not confirmed.

## 7. Offline behaviour

-   Detect network availability.
-   Allow recordings to be queued when offline.
-   Store pending audio and metadata locally.
-   Show a clock icon and a spoken queued/waiting message.
-   Send automatically when connectivity returns.
-   Show a tick only after successful delivery.
-   Prevent duplicate sends using stable message IDs and idempotency
    keys.
-   Preserve original recording time and actual delivery time.
-   Clearly indicate that browser-local data may be lost if site data is
    cleared.

For a no-login local demo, offline sync can be simulated with a local
queue. Real multi-device delivery requires a backend and device
identity.

## 8. Demo mode

The application must include a clearly labelled **SIMULATED MODE**
indicator.

Provide:

-   A prominent **Run Demo** button.
-   A **Noisy Site** toggle.
-   Scripted text, audio playback or browser-generated speech for every
    demo step.
-   A deterministic reset / restart demo action.
-   No requirement for an API key or network to complete the scripted
    demo.
-   Clearly distinguish simulated events from real speech recognition or
    real delivery.

When Noisy Site is enabled, the daily-report flow must deliberately
obscure the cement quantity on the first attempt and trigger the exact
Bengali re-ask. The second attempt should provide a successful value or
allow the demo to exercise the two-failure amber state.

## 9. Supervisor dashboard requirements

Default language: Telugu. Add a clear English toggle.

Dashboard sections:

-   Site overview
-   Worker cards
-   Messages and instructions
-   Daily reports
-   Blockers
-   Materials
-   Safety confirmations

The top priority should be operational exceptions, not decorative
charts.

Sort urgent blockers first. Display worker report cards with clear
labels, quantities, units and timestamps. Aggregate material needs only
when the material and unit match. Never add incompatible units together.

## 10. Technology and implementation constraints

Initial deliverable is a mobile-first web app optimised for Chrome on
Android.

Use:

-   HTML/CSS/TypeScript or a modern React-based frontend.
-   Browser SpeechRecognition / Web Speech API where supported.
-   Browser SpeechSynthesis where supported.
-   A provider abstraction for LLM translation and structured
    extraction.
-   LocalStorage for small application state and IndexedDB for audio
    blobs / larger offline data.
-   A deterministic simulated mode that works without network access.
-   Responsive layouts and large touch targets.

Important browser limitations:

-   Web Speech API availability and language quality vary by browser,
    Android device and locale.
-   Speech recognition may require network access and may not expose
    reliable confidence values.
-   Speech synthesis voice availability differs by device.
-   Do not pretend browser speech recognition is guaranteed to support
    every listed language or dialect.
-   If a feature is unavailable, explain it through audio where possible
    and offer the simulated demo path.
-   Use a backend proxy for any real LLM API key. Never embed a secret
    API key in frontend code.
-   LocalStorage is not appropriate for storing large audio recordings.
    Use IndexedDB for audio blobs and LocalStorage for lightweight
    preferences and state.

This first demo has no login and stores data locally. Clearly label it
as a single-device demonstration, not a production multi-user system.

## 11. Privacy and safety

-   Ask for consent before recording.
-   Show when the microphone is active.
-   Do not record in the background.
-   Provide a way to clear demo data.
-   Do not expose one worker's private information to another worker.
-   Do not treat a translation as a verified safety instruction without
    review when confidence is low.
-   Preserve safety-message audio and confirmation events in the demo
    dataset.
-   Never fabricate real delivery or acknowledgement in live mode.

## 12. Acceptance criteria

The build is acceptable only when all of these can be demonstrated:

1.  Run Demo launches the full Ramesh-to-Bikash scenario.
2.  Ramesh can select Bikash by photo.
3.  Ramesh can record or simulate the Telugu instruction.
4.  Supervisor sees source transcript and English back-translation.
5.  Bikash receives and hears the Bengali message.
6.  Bikash can ask the clarification and Ramesh can reply.
7.  Message states distinguish delivered, played and replied.
8.  Safety instruction shows a red shield.
9.  Safety tick is disabled until full playback completes.
10. Safety acknowledgement appears as Confirmed on the supervisor side.
11. Evening report extracts 200 square feet plastering, 15 cement bags
    used and 10 bags required tomorrow.
12. Missing questions are asked one at a time.
13. Sand shortage is saved as a blocker.
14. The complete report is read back before saving.
15. A "No" response allows correction of only the selected field.
16. Supervisor dashboard shows blocker first and worker report cards.
17. Tomorrow's material totals are grouped by matching material and
    unit.
18. Noisy Site toggle triggers a cement-count re-ask.
19. Two failed attempts result in an amber unclear field while
    preserving audio.
20. Empty/noise input triggers a spoken retry prompt, not an error
    screen.
21. Offline mode queues messages and later simulates or performs sync
    without duplicates.
22. Every worker-facing screen speaks its instruction.
23. Language buttons display their own language names.
24. The demo works without credentials and can be reset.
25. No visible control is decorative or non-functional.

## 13. Delivery expectations

Deliver a complete working project, not just a concept.

Include:

-   Source code
-   Clear project structure
-   README
-   This product brief
-   Environment variable example
-   Setup and run instructions
-   Browser compatibility notes
-   Demo script
-   Test checklist
-   Known limitations
-   Production-readiness gap list

Build the demo first, make every acceptance criterion pass, then
document what must change before real construction-site deployment.

**Final product test:** A worker who cannot read should be able to
receive an instruction, ask a question, acknowledge a safety message and
submit a daily report using voice and simple visual choices alone.
