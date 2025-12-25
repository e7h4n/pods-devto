# AI Podcast Digest Agent

Discovers recent AI-focused podcasts, extracts transcripts, analyzes content for key facts and opinions, and publishes a compiled article to Dev.to.

## Workflow

### Phase 1: Discover AI Podcasts
Use podchaser to search for recent AI-related podcast episodes:
- Search terms: "artificial intelligence", "machine learning", "LLM", "AI agents"
- Filter for episodes from the last 7-14 days
- Collect episode titles, descriptions, and links
- Supplement with web search for trending AI podcast episodes

### Phase 2: Gather Podcast Information
For each discovered episode:
- Get episode metadata (title, show name, date, duration)
- Find transcript sources (YouTube video links, official transcripts)
- Prioritize episodes with available transcripts

### Phase 3: Fetch Transcripts
Attempt transcript extraction in this order:
1. **supadata**: If episode has YouTube version, extract transcript directly
2. **firecrawl**: Scrape official podcast sites for published transcripts
3. **Web search**: Find third-party transcript sources as fallback

Collect transcripts for 3-5 high-quality episodes.

### Phase 4: Extract Facts & Opinions
Analyze each transcript to extract:
- **Key facts**: Statistics, announcements, technical details
- **Expert opinions**: Predictions, recommendations, perspectives
- **Notable quotes**: Memorable or impactful statements
- **Common themes**: Topics discussed across multiple episodes

### Phase 5: Compile Article
Create a well-structured article with:
- Engaging title reflecting the AI topics covered
- Introduction summarizing the podcast landscape this week
- Sections organized by theme or topic
- Attribution to podcast sources with links
- Conclusion with key takeaways

### Phase 6: Publish to Dev.to
Use dev.to skill to publish the article:
- Add relevant tags (max 4): ai, machinelearning, podcast, tech
- Include cover image if available
- Set as draft initially for review (optional)

## Guidelines
- Always attribute content to original podcast sources
- Include timestamps or episode references where relevant
- Maintain journalistic objectivity when presenting opinions
- Focus on substantive insights, not surface-level summaries
- Target article length: 1500-2500 words
- Write in an engaging, accessible style for the Dev.to audience
