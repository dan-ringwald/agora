# Agora — Product Specs

## Vision Statement

Agora is a civic discussion platform for French citizens, designed to replace toxic social media
with structured, authenticated, AI-assisted democratic debate.
The goal is to give citizens, journalists, and elected officials a trustworthy space to discuss
public issues — free from bots, anonymous trolls, and algorithmic radicalization.

## Core Principles

These should guide every product decision:

- Verified identity, protected privacy. Users are real people (verified via FranceConnect),
  but their identity is pseudonymous on the platform.
  Your real name is never displayed — only your chosen handle. This prevents harassment while eliminating bot farms.
- Quality over virality. No engagement-maximizing algorithm.
  Content surfaces by recency, topic relevance, and community curation — never by outrage potential.
- Transparency by design. All AI interventions (summaries, fact checks, topic suggestions)
  are clearly labeled and their methodology is public.

## User Roles

- Citizens — the general public. Can read, post, follow, react.
- Verified Contributors — journalists, researchers, elected officials.
  Same as citizens but with a visible badge. Verification is manual or via
  professional credential (press card, official mandate). Their posts may be pinned to relevant topics.
- Moderators — community-elected or appointed. Handle reports, can freeze threads,
  escalate to admins.
- Admins — platform operators.
  Can approve discussion topics, manage AI settings.

## Feature Specs

### Authentication & Identity

- FranceConnect integration for identity verification at signup (one-time)
- After verification, the user chooses a pseudonym — FranceConnect data is not stored beyond the verification step
- One account per person, enforced at the verification level

### Discussion Topics

Topics are the core unit of the platform — think subreddits, but civic and curated.

- Topics can be suggested by users, then go through a lightweight approval flow (upvotes from existing users + moderator sign-off)
- Topics can be auto-suggested by AI from French news feeds (RSS, official press releases), with a human moderator approving before publication
- Each topic has a clear scope description to keep discussions focused
- Topics have a lifecycle: Open → Summarized → Archived. After a natural wind-down period, the AI produces a closing summary and the topic becomes read-only.

### Posting & Interaction

- Posts within a topic are threaded (reply chains), but the default view is a curated flat digest to avoid rabbit holes
- Post length limit: suggest ~500 characters for thread replies, ~2000 for top-level contributions (encourages quality over noise)
- Reactions are non-polarizing: instead of Like/Dislike, offer "Agree" / "Nuance" / "Disagree" — this surfaces disagreement without rewarding outrage
- Users can have a personal feed (à la Twitter) for posts not tied to a specific topic, followable by other users
- No repost/retweet mechanic — share externally instead. This prevents pile-ons and virality loops.

### AI Features

This is a major differentiator and should be used thoughtfully:

- Thread summary: On any topic with 20+ posts, the AI produces a living summary: main arguments, key points of agreement, key points of disagreement. Updated periodically.
- Viewpoint mapping: A visual or structured breakdown of the different positions expressed (e.g. "3 main perspectives identified"). Helps users understand the landscape before posting.
- Fact-check flags: AI flags claims that contradict known fact-checked sources (linked to décodex, AFP Factuel, etc.). Not a verdict — just a prompt to check sources.
- Topic suggestions from news: AI monitors French news, identifies emerging civic topics, and drafts a topic proposal for moderator review.
- Tone alert: Before posting, if the AI detects aggressive or ad hominem language, it prompts the user to review — not a hard block, just friction.

All AI features should have a "Why did AI flag this?" explainer available on tap.

###  Journalist & Politician Publishing

- Verified Contributors can publish longer-form communications (op-eds, press releases, official statements) tied to a topic
- These are clearly distinguished from regular user posts
- Users can comment directly under them — making it a two-way channel rather than broadcast-only
- This is a direct answer to the README's goal of providing an alternative to X for official communications
