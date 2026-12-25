# Graph Report - AgoraHub  (2026-12-25)

## Corpus Check
- 206 files · ~149,875 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 46 file(s) not represented in the graph (top: (none) 11, .xml 11, .log 10)

## Summary
- 1411 nodes · 2611 edges · 162 communities (65 shown, 97 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 139 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `5092ef6a`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- rag.service.js
- helpers.js
- MemberCommunityApp.tsx
- bot.routes.js
- askBot
- Collapsible.tsx
- ref_react
- api.ts
- queryLLM
- prompt.js
- reset-project.js
- AdminCommunityApp.tsx
- app/_layout.tsx
- server.js
- AIChatUI.tsx
- nlp.service.js
- nlp-service/package.json
- expo
- queryOllama
- @react-navigation/native
- NLPService
- dependencies
- query
- expo-linear-gradient
- Frontend/package.json
- ai-chat-interface/package.json
- MainApplication.kt
- MetricsCollector
- nlp-service
- dependencies
- nlp-service/index.js
- Backend/package.json
- PollMessageCard.tsx
- node.js
- MainActivity.kt
- devDependencies
- moderation.service.js
- handleTranslationQuery
- CommunityScreen
- ChatWindow.tsx
- ref_axios
- ai-chat-interface/eslint.config.js
- check_password_match.js
- NLPSocketService
- jsonwebtoken
- logger.js
- ViewPetitionsScreen.tsx
- dependencies
- scripts
- ComplaintDetailsScreen.tsx
- Sidebar.tsx
- vite.config.js
- api.test.js
- devDependencies
- TabBarBackground.ios.tsx
- scripts
- tsconfig.json
- ref_pg
- db.js
- migrate_anonymous_messages.js
- Database Setup
- CommunityScreen
- Welcome to your Expo app 👋
- scripts
- test_rag_config.js
- scripts/test_events.js
- test_periodic_summaries.js
- metro.config.js
- React + Vite
- migrate.js
- verify_community_access.js
- expo-symbols
- AppThemeContext.ts
- package.json
- add_events_enabled.js
- add_location_column.js
- add_pending_status.js
- add_test_user_to_community.js
- check_all_memberships.js
- check_archive_status.js
- check_columns.js
- check_constraints.js
- check_db.js
- check_memberships_schema.js
- check_petitions_schema.js
- check_raw_db.js
- check_schema.js
- check_users_membership.js
- create_follow_up_table.js
- create_reactions_table.js
- find_comm.js
- find_valid_pair.js
- fix_events_table.js
- migrate_complaints_schema.js
- scripts
- quick_test.js
- check_users.js
- test_ollama.js
- add-nlp-analysis-columns.js
- drop_problem_statement.js
- setup_bot_history_tables.js
- Backend/test_complaints.js
- test_members.js
- test_poll_voting.js
- test_status_new.js
- test_submit_complaint.js
- test_submit_petition.js
- verify_fixes.js
- verify_join_requests.js
- verify_poll.js
- direct_api_test.js
- explore.tsx
- frontend_simulation_test.js
- network_test_mobile.js
- test_api.js
- test_complaints.js
- test_event_creation_now.js
- test_events.js
- test_eventscreenhead.js
- test_eventscreenhead_detailed.js
- mock-nlp.js
- pull-model.sh
- crypto-js@^4.2.0
- express@^4.22.1
- express-rate-limit@^7.2.0
- ioredis
- langdetect
- node-cache@^5.1.2
- pgvector
- global.d.ts
- expo-constants
- expo-device@^55.0.10
- expo-font
- expo-image@~3.0.11
- expo-image-picker
- expo-linking@~8.0.11
- expo-notifications@^55.0.13
- expo-splash-screen@~31.0.13
- expo-system-ui@~6.0.9
- expo-web-browser
- memoize-one@^6.0.0
- react-icons@^5.5.0
- @react-native-community/datetimepicker@8.4.4
- react-native-gesture-handler@~2.28.0
- react-native-safe-area-context@~5.6.0
- react-native-web@^0.21.0
- react-native-webview@13.15.0
- react-native-worklets@0.5.1
- @react-navigation/elements
- react-native-vector-icons.d.ts

## God Nodes (most connected - your core abstractions)
1. `react-native` - 51 edges
2. `askBot()` - 47 edges
3. `summarizeFromChatMessages()` - 32 edges
4. `@react-native-async-storage/async-storage` - 32 edges
5. `query()` - 30 edges
6. `queryLLM()` - 29 edges
7. `NLPService` - 22 edges
8. `@react-navigation/native` - 22 edges
9. `buildDeterministicAnswer()` - 21 edges
10. `API_BASE_URL` - 21 edges

## Surprising Connections (you probably didn't know these)
- `test()` --calls--> `summarizeFromChatMessages()`  [EXTRACTED]
  test_summary_direct.js → Backend/nlp-service/services/rag.service.js
- `test()` --calls--> `queryOllama()`  [EXTRACTED]
  test_1b_speed.js → Backend/nlp-service/services/rag.service.js
- `runTest()` --calls--> `askBot()`  [EXTRACTED]
  Backend/scripts/test-multilingual.js → Backend/nlp-service/services/rag.service.js
- `checkNlpAuditTable()` --calls--> `query()`  [EXTRACTED]
  Backend/nlp-service/services/moderation.service.js → Backend/nlp-service/config/database.js
- `getModerationStats()` --calls--> `query()`  [EXTRACTED]
  Backend/nlp-service/services/moderation.service.js → Backend/nlp-service/config/database.js

## Import Cycles
- 2-file cycle: `Frontend/app/_layout.tsx -> Frontend/components/GlobalBackground.tsx -> Frontend/app/_layout.tsx`

## Communities (162 total, 97 thin omitted)

### Community 0 - "rag.service.js"
Cohesion: 0.06
Nodes (36): PROMPT_NOTIFICATION_SUMMARY(), addDocument(), AI_PROVIDER, axios, buildSingleItemSummaryResponse(), cleanSummaryText(), compactSingleLine(), countNumberedTopLevelLines() (+28 more)

### Community 1 - "helpers.js"
Cohesion: 0.05
Nodes (6): capitalize(), crypto, deepClone(), retry(), sleep(), toTitleCase()

### Community 2 - "MemberCommunityApp.tsx"
Cohesion: 0.07
Nodes (38): BotHistoryItem, CachedChatbotMessage, ChatbotMessage, Community, darkTheme, HomeIcon(), lightTheme, mediaOptions (+30 more)

### Community 3 - "bot.routes.js"
Cohesion: 0.09
Nodes (28): logger, checkRateLimit(), jwt, requireRole(), verifyCommunityAccess(), verifyToken(), adaptiveRateLimit(), endpointRateLimit() (+20 more)

### Community 4 - "askBot"
Cohesion: 0.11
Nodes (36): askBot(), cleanLLMOutput(), continueConversation(), extractItemReference(), fetchCommunityChatMessages(), fetchCommunityComplaints(), fetchCommunityPetitions(), formatItemContext() (+28 more)

### Community 5 - "Collapsible.tsx"
Cohesion: 0.10
Nodes (24): styles, TabLayout(), Collapsible(), styles, HapticTab(), HelloWave(), styles, ParallaxScrollView() (+16 more)

### Community 6 - "ref_react"
Cohesion: 0.07
Nodes (21): Community, styles, UserCommunity, Community, CommunityMember, styles, UserCommunity, Member (+13 more)

### Community 7 - "api.ts"
Cohesion: 0.08
Nodes (24): ApiErrorResponse, styles, styles, { width, height }, FormErrors, LoginFormData, LoginScreen(), styles (+16 more)

### Community 8 - "queryLLM"
Cohesion: 0.17
Nodes (30): formatMessagesAsTranscript(), buildAbuseAnswer(), buildAnnouncementAnswer(), buildCategorizationAnswer(), buildDeterministicAnswer(), buildDeterministicPerMessageRecommendations(), buildDeterministicRecommendations(), buildDeterministicSolutions() (+22 more)

### Community 9 - "prompt.js"
Cohesion: 0.12
Nodes (24): detectIntent(), getAnnouncementPrompt(), getApprovalSuggestionPrompt(), getCategorizationPrompt(), getComplaintSummaryPrompt(), getDuplicationPrompt(), getGeneralQuestionPrompt(), getListRecordsPrompt() (+16 more)

### Community 10 - "reset-project.js"
Cohesion: 0.07
Nodes (17): fs, path, { Pool }, path, runTest(), fs, path, { Pool } (+9 more)

### Community 11 - "AdminCommunityApp.tsx"
Cohesion: 0.09
Nodes (26): AdminCommunityApp(), AdminCommunityNavigationProp, AdminCommunityRouteProp, adminFeatures, BotHistoryItem, CachedChatbotMessage, ChatbotMessage, Community (+18 more)

### Community 12 - "app/_layout.tsx"
Cohesion: 0.10
Nodes (23): AppContext, RootLayout(), ChatbotMessage, darkTheme, { height }, lightTheme, Petition, PetitionStatus (+15 more)

### Community 13 - "server.js"
Cohesion: 0.08
Nodes (18): analyzeContentWithLLM(), isOllamaAvailable(), checkOllamaHealth(), validateOllamaModels(), app, bcrypt, bodyParser, compression (+10 more)

### Community 14 - "AIChatUI.tsx"
Cohesion: 0.19
Nodes (21): AIChatScreen(), BotHistoryItem, BotHistoryItem, ComplaintAIChatScreen(), BotHistoryItem, PetitionAIChatScreen(), AIChatUI(), AIChatUIProps (+13 more)

### Community 15 - "nlp.service.js"
Cohesion: 0.20
Nodes (20): logPerformance(), getBotSession(), getCache(), getModelCacheKey(), getRateLimitKey(), Redis, setBotSession(), setCache() (+12 more)

### Community 16 - "nlp-service/package.json"
Cohesion: 0.11
Nodes (23): author, dependencies, axios@^1.13.5, dotenv@^17.3.1, express@^5.2.1, pg@^8.18.0, redis@^5.10.0, sentiment@^5.0.2 (+15 more)

### Community 17 - "expo"
Cohesion: 0.08
Nodes (23): backgroundColor, foregroundImage, adaptiveIcon, edgeToEdgeEnabled, typedRoutes, expo, android, experiments (+15 more)

### Community 18 - "queryOllama"
Cohesion: 0.13
Nodes (19): PROMPT_NORMALIZE_ENGLISH_FOR_TAMIL(), PROMPT_TRANSLATE(), PROMPT_TRANSLATE_ENGLISH_TO_TAMIL(), cleanTranslatedText(), containsTamilScript(), isStructuredIssueList(), queryOllama(), safeTranslateText() (+11 more)

### Community 19 - "@react-navigation/native"
Cohesion: 0.10
Nodes (14): Event, styles, { width }, FormErrors, LANGUAGES, styles, { width, height }, ChatMessage (+6 more)

### Community 21 - "dependencies"
Cohesion: 0.09
Nodes (22): dependencies, axios@^1.13.2, expo-document-picker@~14.0.8, expo-linear-gradient@^15.0.8, expo-router@~6.0.21, expo-status-bar@~3.0.9, @expo/vector-icons@^15.0.2, jwt-decode@^4.0.0 (+14 more)

### Community 22 - "query"
Cohesion: 0.14
Nodes (19): { Pool }, query(), { toSql }, vectorSearch(), clearBotHistory(), deleteBotHistoryEntry(), deleteDocument(), ensureBotHistoryTable() (+11 more)

### Community 23 - "expo-linear-gradient"
Cohesion: 0.13
Nodes (15): ChatHistoryItem, Message, styles, { width, height }, GlassCard(), ImagePickerIcon(), InputField(), ProfileScreen() (+7 more)

### Community 24 - "Frontend/package.json"
Cohesion: 0.11
Nodes (18): @expo-google-fonts/style-script@^0.4.2, expo-haptics@~15.0.8, react@19.1.0, @react-native-community/slider@5.0.1, react-native-screens@~4.16.0, react-native-svg@^15.12.1, @react-navigation/native-stack@^7.3.10, react (+10 more)

### Community 25 - "ai-chat-interface/package.json"
Cohesion: 0.15
Nodes (17): devDependencies, autoprefixer@^10.4.27, eslint@^9.39.4, postcss@^8.5.8, tailwindcss@^4.2.2, @types/react@^19.2.14, @types/react-dom@^19.2.3, eslint (+9 more)

### Community 27 - "MetricsCollector"
Cohesion: 0.17
Nodes (5): getCacheStats(), getModelStatus(), MetricsCollector, metricsCollector, os

### Community 28 - "nlp-service"
Cohesion: 0.12
Nodes (16): build, depends_on, environment, ports, volumes, image, ports, volumes (+8 more)

### Community 29 - "dependencies"
Cohesion: 0.12
Nodes (17): dependencies, axios@^1.7.2, cors@^2.8.5, dotenv@^16.6.1, express-validator@^7.0.1, helmet@^7.1.0, pg@^8.20.0, socket.io@^4.7.5 (+9 more)

### Community 30 - "nlp-service/index.js"
Cohesion: 0.12
Nodes (10): app, axios, express, extraToxicWords, Filter, pgPool, { Pool }, Redis (+2 more)

### Community 31 - "Backend/package.json"
Cohesion: 0.13
Nodes (14): author, compression@^1.7.4, @xenova/transformers@^2.17.2, description, engines, node, keywords, license (+6 more)

### Community 32 - "PollMessageCard.tsx"
Cohesion: 0.18
Nodes (13): Bar(), GRAD, PollData, PollMessageCard(), PollMessageCardProps, PollOption, ResultsChart(), s (+5 more)

### Community 33 - "node.js"
Cohesion: 0.18
Nodes (11): bad-words@^3.0.4, answerPolicyQuestion(), app, getEmbeddingPipeline(), getLLMPipeline(), pool, profanityFilter, searchSimilarEmbeddings() (+3 more)

### Community 35 - "devDependencies"
Cohesion: 0.14
Nodes (13): { defineConfig }, expoConfig, devDependencies, @babel/core@^7.25.2, eslint@^9.25.0, eslint-config-expo@~10.0.0, @types/react@~19.1.10, typescript@~5.9.2 (+5 more)

### Community 36 - "moderation.service.js"
Cohesion: 0.27
Nodes (11): transaction(), logAudit(), redactPII(), batchModerate(), checkNlpAuditTable(), crypto, generateTextHash(), getModerationStats() (+3 more)

### Community 37 - "handleTranslationQuery"
Cohesion: 0.19
Nodes (13): formatMessagesAsList(), PROMPT_DETECT_LANGUAGE(), PROMPT_SUMMARISE_IN_LANGUAGE(), PROMPT_TRANSLATE_AND_ANALYSE(), detectLanguageHeuristic(), detectLanguageOfMessages(), detectLanguageOfText(), extractInlineTextToTranslate() (+5 more)

### Community 38 - "CommunityScreen"
Cohesion: 0.24
Nodes (8): CommunityScreen(), demoteMember(), fetchCommunities(), fetchCommunityMembers(), handleCreateCommunity(), handleJoinCommunity(), openMemberList(), promoteMember()

### Community 39 - "ChatWindow.tsx"
Cohesion: 0.33
Nodes (8): AIBrainIcon(), ChatWindow(), ChatWindowProps, cn(), Message, MessageBubble(), MessageBubbleProps, lucide-react

### Community 40 - "ref_axios"
Cohesion: 0.18
Nodes (4): axios, axios, axios, axios

### Community 41 - "ai-chat-interface/eslint.config.js"
Cohesion: 0.20
Nodes (8): @eslint/js@^9.39.4, eslint-plugin-react-hooks@^7.0.1, eslint-plugin-react-refresh@^0.5.2, globals@^17.4.0, @eslint/js, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals

### Community 42 - "check_password_match.js"
Cohesion: 0.20
Nodes (6): bcrypt@^6.0.0, bcrypt, { Pool }, bcrypt, { Pool }, bcrypt

### Community 44 - "jsonwebtoken"
Cohesion: 0.22
Nodes (6): jwt, jwt, payload, token, jsonwebtoken@^9.0.2, jsonwebtoken

### Community 45 - "logger.js"
Cohesion: 0.22
Nodes (7): auditLogger, fs, logFormat, logRequest(), logsDir, path, winston

### Community 46 - "ViewPetitionsScreen.tsx"
Cohesion: 0.22
Nodes (7): ChatMessage, darkTheme, lightTheme, Petition, PetitionStatus, styles, { width }

### Community 47 - "dependencies"
Cohesion: 0.25
Nodes (8): dependencies, lucide-react@^0.577.0, react@^19.2.4, react-dom@^19.2.4, tailwind-merge@^3.5.0, react, react-dom, tailwind-merge

### Community 48 - "scripts"
Cohesion: 0.25
Nodes (8): scripts, dev, lint, migrate, models:pull, seed, start, test

### Community 49 - "ComplaintDetailsScreen.tsx"
Cohesion: 0.25
Nodes (6): ChatbotMessage, Complaint, darkTheme, { height }, lightTheme, styles

### Community 50 - "Sidebar.tsx"
Cohesion: 0.33
Nodes (6): clsx@^2.1.1, ChatHistoryItem, cn(), Sidebar(), SidebarProps, clsx

### Community 51 - "vite.config.js"
Cohesion: 0.29
Nodes (6): @tailwindcss/vite@^4.2.2, vite@^8.0.1, @vitejs/plugin-react@^6.0.1, @tailwindcss/vite, vite, @vitejs/plugin-react

### Community 52 - "api.test.js"
Cohesion: 0.29
Nodes (4): jwt, request, supertest@^6.3.4, supertest

### Community 53 - "devDependencies"
Cohesion: 0.29
Nodes (7): devDependencies, eslint@^10.0.1, jest@^25.0.0, nodemon@^3.1.0, eslint, jest, nodemon

### Community 54 - "TabBarBackground.ios.tsx"
Cohesion: 0.29
Nodes (4): expo-blur@~15.0.8, @react-navigation/bottom-tabs@^7.3.10, expo-blur, @react-navigation/bottom-tabs

### Community 55 - "scripts"
Cohesion: 0.29
Nodes (7): scripts, android, ios, lint, reset-project, start, web

### Community 56 - "tsconfig.json"
Cohesion: 0.29
Nodes (6): compilerOptions, paths, strict, extends, include, expo/tsconfig.base

### Community 59 - "migrate_anonymous_messages.js"
Cohesion: 0.33
Nodes (3): dotenv, path, { Pool }

### Community 60 - "Database Setup"
Cohesion: 0.33
Nodes (5): After Setup:, Backend Setup Instructions, Database Setup, Database Tables Created:, Quick Fix:

### Community 61 - "CommunityScreen"
Cohesion: 0.47
Nodes (4): CommunityScreen(), fetchCommunities(), handleCreateCommunity(), handleJoinCommunity()

### Community 62 - "Welcome to your Expo app 👋"
Cohesion: 0.33
Nodes (5): Get a fresh project, Get started, Join the community, Learn more, Welcome to your Expo app 👋

### Community 63 - "scripts"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, preview

### Community 65 - "scripts/test_events.js"
Cohesion: 0.50
Nodes (4): axios, makeUserHead(), { Pool }, testEventCreation()

### Community 66 - "test_periodic_summaries.js"
Cohesion: 0.50
Nodes (4): axios, makeUserHead(), { Pool }, testPeriodicSummaries()

### Community 67 - "metro.config.js"
Cohesion: 0.40
Nodes (4): config, { getDefaultConfig }, expo@~54.0.30, expo

### Community 68 - "React + Vite"
Cohesion: 0.50
Nodes (3): Expanding the ESLint configuration, React Compiler, React + Vite

### Community 74 - "AppThemeContext.ts"
Cohesion: 0.50
Nodes (3): AppContext, AppThemeContextValue, ThemeMode

### Community 75 - "package.json"
Cohesion: 0.67
Nodes (3): dependencies, react-native-safe-area-context@^5.6.2, react-native-safe-area-context

### Community 96 - "scripts"
Cohesion: 0.67
Nodes (3): scripts, start, test

## Knowledge Gaps
- **1 isolated node(s):** `expo/tsconfig.base`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 631 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **97 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react-native` connect `ref_react` to `PollMessageCard.tsx`, `MemberCommunityApp.tsx`, `Collapsible.tsx`, `api.ts`, `expo-symbols`, `AdminCommunityApp.tsx`, `app/_layout.tsx`, `AIChatUI.tsx`, `ViewPetitionsScreen.tsx`, `ComplaintDetailsScreen.tsx`, `explore.tsx`, `@react-navigation/native`, `dependencies`, `TabBarBackground.ios.tsx`, `expo-linear-gradient`, `Frontend/package.json`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._
- **What connects `expo/tsconfig.base` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `rag.service.js` be split into smaller, more focused modules?**
  _Cohesion score 0.057971014492753624 - nodes in this community are weakly interconnected._
- **Why does `logger` connect `bot.routes.js` to `rag.service.js`, `helpers.js`, `moderation.service.js`, `server.js`, `logger.js`, `nlp.service.js`, `queryOllama`, `MetricsCollector`?**
  _High betweenness centrality (0.047) - this node is a cross-community bridge._
- **Should `helpers.js` be split into smaller, more focused modules?**
  _Cohesion score 0.04756871035940803 - nodes in this community are weakly interconnected._
- **Why does `@react-native-async-storage/async-storage` connect `api.ts` to `PollMessageCard.tsx`, `MemberCommunityApp.tsx`, `ref_react`, `AdminCommunityApp.tsx`, `app/_layout.tsx`, `AIChatUI.tsx`, `ViewPetitionsScreen.tsx`, `ComplaintDetailsScreen.tsx`, `@react-navigation/native`, `dependencies`, `expo-linear-gradient`, `Frontend/package.json`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Should `MemberCommunityApp.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.06736353077816493 - nodes in this community are weakly interconnected._