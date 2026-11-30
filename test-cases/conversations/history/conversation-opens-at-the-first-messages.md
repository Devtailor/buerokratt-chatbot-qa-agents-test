---
title: Conversations → History → Conversation opens at the first messages
issues: [3]
verification: AUTOMATED
playwright:
---

**PRECONDITIONS:**

1. The person is on `/chat/history`.
2. At least one saved conversation is visible in the history list.

**STEPS:**

1. Open a conversation from the history list.

**EXPECTED RESULTS:**

1. The opened conversation is positioned at the top by default.
2. The first messages in the conversation are visible without scrolling up.
3. The person can scroll down to continue reading newer messages.
