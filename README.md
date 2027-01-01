Dayly
More than answers. A conversation that continues.

Dayly is an AI conversation companion designed for natural, everyday
conversations. It helps people talk about their day, plans, interests,
and ongoing projects through text and voice. With permission, Dayly can
remember useful details and follow up on previous conversations.

Dayly is transparent about being AI. Its goal is to make conversations
feel natural and continuous---not to pretend to be human.
✨ Features
- Natural AI chat --- conversational responses that use relevant
  context.
- Conversation memory --- remember user-approved details and
  revisit previous topics.
- Daily check-ins --- optional, scheduled conversations such as
  morning, midday, or evening check-ins.
- Voice conversations --- speech-to-text and text-to-speech
  support.
- Personalisation --- language, tone, response length, and voice
  preferences.
- Conversation history --- review, search, and manage previous
  chats.
- Privacy controls --- review and delete memories, manage
  permissions, and control notifications.
- Light and dark themes --- comfortable interface options.
🧭 How it works
1. A user starts a text or voice conversation.
2. Dayly generates a response using the current conversation and
   relevant, permitted context.
3. If memory is enabled, useful user-approved details can be saved and
   managed.
4. If check-ins are enabled, Dayly may send a notification during the
   user's chosen time window.
5. The user remains in control of memory, notifications, and voice
   features.
🏗️ Architecture
The architecture below is a proposed starting point. Specific providers
and technologies can be selected during implementation.
                Mobile / Web App
                       |
                 Backend API
                       |
       +---------------+---------------+
       |               |               |
 Authentication   Conversation       User Settings
                    Service
                       |
             Context & Memory Layer
                       |
                AI Model Provider
                       |
       +---------------+---------------+
       |               |               |
   Database       Voice Services    Safety Checks
       |
 Check-in Scheduler
       |
 Push Notifications
Suggested technology options
  Layer                Possible technologies
  Mobile app           Flutter
Backend API          Python / FastAPI or Node.js / NestJS
Database             PostgreSQL
Cache and jobs       Redis and background workers
AI conversations     LLM provider API
Speech recognition   Speech-to-text provider
AI voice             Text-to-speech provider
Notifications        Firebase Cloud Messaging / APNs
Web app              To be selected

These are recommendations, not confirmed implementation choices.
📱 Main application screens
- Welcome and onboarding
- Home and AI chat
- Voice conversation
- Conversation history
- Memory centre
- Daily check-in settings
- Personalisation
- Privacy and account settings
🚀 Project status
Status: Product planning / early development

The initial MVP is planned around:
- [ ] Authentication and onboarding
- [ ] Text chat with streaming responses
- [ ] Conversation history
- [ ] User-controlled memory
- [ ] Memory review, edit, and delete
- [ ] Optional scheduled check-ins
- [ ] Quiet hours and notification controls
- [ ] Basic personalisation
- [ ] Privacy and account deletion
- [ ] Automated tests and security review
Planned follow-up work:
- [ ] Speech-to-text
- [ ] Text-to-speech
- [ ] Voice selection
- [ ] Improved memory retrieval
- [ ] Conversation search
- [ ] Low-latency two-way voice
🔐 Privacy and safety
Privacy is a core product requirement.
- Dayly must clearly identify itself as AI.
- Memory and proactive check-ins must be optional and user-controlled.
- Users must be able to inspect, correct, and delete saved memories.
- The app must not record audio without clear user action and
  permission.
- Private conversations must not be exposed to other users.
- Provider credentials must remain on the server.
- Data must be protected in transit and at rest.
- Users must have clear account and data deletion options.
- The product must not pressure users to keep chatting or replace
  real-world relationships.
🛠️ Development setup
The implementation stack and repository structure have not yet been
finalised.

Once the project stack is selected, add the exact setup instructions
here, including:
1. Required language and framework versions.
2. Installation commands.
3. Environment variable setup.
4. Database migration and seed commands.
5. Local development commands.
6. Test and build commands.
Never commit real API keys, passwords, tokens, private certificates, or
production environment files. Provide an .env.example containing
placeholder values instead.
⚙️ Configuration
A future .env.example may contain variables such as:
APP_ENV=development
DATABASE_URL=
REDIS_URL=
AI_PROVIDER_API_KEY=
SPEECH_TO_TEXT_API_KEY=
TEXT_TO_SPEECH_API_KEY=
PUSH_NOTIFICATION_CONFIG=
Use only the variables required by the selected implementation. Keep
actual secrets out of source control.
🧪 Quality goals
Before a public release, test:
- Conversation context and memory accuracy.
- Memory consent and deletion.
- Notification schedules, quiet hours, and duplicate prevention.
- Voice permissions and recording indicators.
- Authentication and user-data isolation.
- API rate limits and error handling.
- Accessibility and light/dark themes.
- Backup, restore, and account deletion workflows.
🤝 Contributing
Contribution guidelines will be added when the repository structure and
development workflow are established.

For proposed changes, include:
- A clear description of the change.
- The reason for the change.
- Relevant screenshots for UI updates.
- Tests or steps used to verify the change.
📄 License
No license has been selected yet. Until a license is added to this
repository, do not assume that the code is available for reuse,
redistribution, or commercial use.
📌 Product definition
Dayly is an AI conversation companion that helps people talk about
everyday life through natural text and voice conversations, with
user-controlled memory and optional daily check-ins.
Dayly is a working product name. Brand, domain, and trademark
availability have not yet been verified.
