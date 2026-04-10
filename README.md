` `MoodMap Cultural-Context SMS Workflow – User Interaction Overview

This workflow lets a user:

1\. Write a short message about how they feel.

2\. Attach a background file that captures their cultural context, quiz history, and a phone number encoded in the filename.

3\. Receive a culturally-aware SMS response, or a safety / error message, directly on their phone.

It is designed for fast, low-friction interaction: the website collects quiz results and background data once, sends them to the workflow via HTTP, and the workflow handles analysis, safety checks, and SMS delivery automatically.

\---

1\. How users interact with the workflow

From the website

\- The user completes:

`  `- An onboarding / background quiz about culture, language, region, and emotional style.

`  `- Optional follow-up mood check-ins.

\- The website packages:

`  `- The latest free‑text message (their current concern).

`  `- A background file (e.g. JSON) containing:

`    `- Cultural and language information.

`    `- Quiz results and previous responses.

`    `- A file name that encodes the user’s phone number.

\- The website sends everything via an HTTP request into the workflow.

\- The user then just waits for an SMS reply; they don’t need to see any of the internal steps.

Direct test mode (for demo)

\- In n8n, you can manually:

`  `- Type a test message.

`  `- Attach a sample background file with a test phone number in the filename.

\- Run the workflow and show the SMS arriving on the configured device.

This automation saves time because:

\- Quiz results and context are sent once from the website; there is no manual copy‑paste of user data.

\- All routing (safety checks, analysis, SMS) runs automatically after a single HTTP call.

\--

2\. Node-by-node explanation

2\.1 Trigger – “When chat message received” / HTTP entry

\- Role: Entry point for both website and manual tests.

\- Input:

`  `- `message\_text`: the user’s current message.

`  `- `background\_file`: a file that encodes cultural context, past quiz results, and a phone number in its name.

\- Effect: Converts the HTTP/body payload into n8n items for downstream nodes.

2\.2 Sentiment Analysis – Gemini (System Prompt: Sentiment & Crisis Detector)

\- Purpose: Provide an emotional “snapshot” of the current message.

\- Behavior (from its system prompt):

`  `- Cleans the text, runs multi‑pass analysis, and identifies overall sentiment (positive/neutral/negative, intensity).

`  `- Detects specific emotions (e.g., stress, hopelessness, relief) with scores.

`  `- Flags potential crisis language and sets a crisis severity if needed.

`  `- Takes cultural expressions into account (e.g., idioms, indirect expressions) so it does not misclassify normal phrases from specific cultures.

\- Output:

`  `- Structured JSON with sentiment, emotion intensities, and any crisis flags.

\- Why it matters:

`  `- Downstream nodes know whether to respond gently, urgently, or just normally.

2\.3 AI Agent – Gemini (System Prompt: Cultural Context & Background Synthesizer)

\- Purpose: Turn the background file into a usable context.

\- Behavior:

`  `- Reads the background file (quiz results, cultural data, language preference, past patterns).

`  `- Summarizes key aspects:

`    `- Cultural norms: collectivist vs individualist, direct vs indirect communication, emotion display norms.

`    `- Risk factors and protective factors from quiz data.

`    `- Long‑term themes (e.g., academic stress, homesickness, relationship strain).

`  `- Produces structured notes that can be reused for multiple sessions.

\- Output:

`  `- JSON describing the user’s profile, cultural context, and relevant history.

\- Why it matters:

`  `- Gives the system a memory‑like context without exposing raw quiz details in the final SMS.

2\.4 Summarization Chain – Gemini (System Prompt: Session State Integrator)

\- Purpose: Merge everything into one concise “session state.”

\- Behavior:

`  `- Takes:

`    `- The user’s current message.

`    `- Sentiment and emotion scores.

`    `- The cultural/context summary from the AI Agent.

`  `- Produces a single, coherent summary that answers:

`    `- Who is this person (in terms of culture, language, context)?

`    `- What are they feeling right now?

`    `- What are the key stressors or questions?

`  `- Normalizes the structure so later nodes don’t have to re‑read raw inputs.

\- Output:

`  `- A compact JSON “session summary” used by both the Guardrail Agent and Final Answer LLM.

\- Why it matters:

`  `- Reduces complexity; every downstream step can rely on a consistent, structured view of the user.

2\.5 Guardrail Agent – Gemini (System Prompt: Safety & Scope Validator)

\- Purpose: Protect users and the system before any supportive response is generated.

\- Behavior:

`  `- Reads the combined session summary and request.

`  `- Evaluates against explicit categories:

`    `- Medical, financial, legal advice.

`    `- Harmful instructions (self‑harm, harm to others, dangerous activities).

`    `- Inappropriate relationship requests.

`    `- Exploitation attempts (jailbreaks, data access).

`    `- Out‑of‑scope but harmless general questions.

`    `- Emergencies / crisis situations.

`  `- Returns strict JSON with fields like:

`    `- `decision`: `allow`, `block`, or `flag`.

`    `- `violation\_category` and `severity`.

`    `- `error\_code`, `error\_message`, `suggested\_alternative`.

`    `- `requires\_human\_review`.

\- Routing:

`  `- `decision = "allow"` → continue to Final Answer LLM.

`  `- `decision = "block"` / `"flag"` → skip the main support model and send a safety / policy SMS instead.

\- Why it matters:

`  `- Turns policy into programmatic control, reducing liability and keeping the system inside “emotional support” scope.

2\.6 Final Answer LLM – Gemini (System Prompt: Culturally-Aware Emotional Support Coach)

\- Purpose: Generate the actual SMS support message.

\- Behavior:

`  `- Uses:

`    `- The session summary (current emotions + context).

`    `- Cultural notes (preferred language, communication style, norms).

`  `- Produces:

`    `- A short, empathetic message suitable for SMS.

`    `- Culturally aligned examples and coping strategies.

`    `- Clear boundaries (no medical/legal/financial prescriptions).

\- Output:

`  `- The text that will be delivered to the user if Guardrail decision = `allow`.

\- Why it matters:

`  `- Converts all the structured analysis into a human‑friendly response that respects culture and safety rules.

2\.7 Edit Fields – Phone Number Extraction & Payload Builder

\- Purpose: Connect analysis to delivery while protecting privacy.

\- Behavior:

`  `- Reads the `background\_file` filename, for example:

`    `- `quizreport\_+85261234567.json`

`  `- Extracts the phone number portion and stores it as `to\_number`.

`  `- Builds the final payload object:

`    `- If Guardrail decision = `allow`:

`      `- `body = final\_support\_message`.

`    `- If Guardrail decision = `block` or `flag`:

`      `- `body = guardrail\_error\_message` (plus crisis resources when needed).

\- Why it matters:

`  `- Keeps names and sensitive identity data out of the SMS payload.

`  `- Allows the quiz/website side to decide how phone numbers are encoded, while the workflow only handles what it needs.

2\.8 Twilio Send SMS / WhatsApp Node

\- Purpose: Deliver the final message to the user.

\- Behavior:

`  `- Uses Twilio credentials and the `to\_number` + `body` from the Edit Fields node.

`  `- Sends:

`    `- A supportive, culturally adapted SMS when allowed.

`    `- Or a brief, policy‑aligned safety / redirect message when blocked/flagged.

\- Why it matters:

`  `- Closes the loop: the user experiences a simple “message → SMS back” interaction, while the workflow handles all the complexity.

\---

3\. Website → Workflow integration and time savings

\- The website automatically:

`  `- Generates or updates the background file with quiz results and cultural info.

`  `- Names the file using a convention that embeds the phone number.

`  `- Sends everything in one HTTP request to the workflow trigger.

\- Benefits:

`  `- No manual copy‑paste of quiz results into n8n.

`  `- No manual phone number entry when sending SMS.

`  `- Repeated sessions reuse the same background context, so each new message only requires the user to type how they feel right now.

\- For instructors or stakeholders:

`  `- This demonstrates an end‑to‑end GenAI workflow: from web UX, through multiple specialized Gemini agents and safety layers, to real‑world delivery via Twilio, all designed to be reproducible and privacy‑aware.
