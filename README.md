<img src="assets/logo.png" width="64" height="64" alt="PodcastAI">

# PodcastAI for Perplexity Computer

[Français](docs/fr.md) · [Deutsch](docs/de.md) · [Español](docs/es.md)

Search podcast transcripts, create Shorts and track episode downloads.

> Find the moment in our latest interview when the guest changed their mind. Quote the speaker, give me the timestamp and include the sentence that follows. Leave the episode unchanged.

## Import the plugin

You need a paid PodcastAI workspace, access to your show and a plan with Perplexity Computer. Your organization may limit custom plugins.

1. In Perplexity, open **Plugins → Add custom → Import plugin from GitHub**.
2. Paste `https://github.com/podcastai/perplexity-plugin`.
3. Check that the plugin lists six skills and the PodcastAI connector. Select **Connect**, sign in to PodcastAI and choose a workspace.
4. Choose **View Shows and Analytics** for read-only access. Ask “Which workspace and shows can you see?” before asking about an episode.

[Perplexity import guide](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin) · [Connect the MCP server separately](https://podcastai.com/docs/help/mcp/perplexity-cursor#perplexity) · [Permissions and AI usage](https://podcastai.com/docs/help/mcp/permissions)

## Six skills

- **Launch an Episode** coordinates the steps from recording to release.
- **Write Episode Details** drafts titles, descriptions and chapters from the transcript.
- **Pick and Trim Shorts** finds moments worth sharing and helps you adjust the cut.
- **Post Shorts** prepares social posts for review and scheduling.
- **Publish an Episode** checks release details and asks for approval.
- **Review Podcast Performance** compares confirmed downloads and suggests follow-up topics.

Your workspace role limits what you can authorize. Generating content and rendering clips use your workspace’s AI allowance. Review each episode or post before approving it.

## Which AI services process your requests?

When you ask PodcastAI to draft titles, descriptions, chapters or key points, PodcastAI sends relevant episode text to OpenAI. An AI model run by OpenAI writes the draft. For social posts, PodcastAI can send clip text to OpenAI and Anthropic, whose models write or review the posts.

When you ask Chloe, PodcastAI’s assistant, to recommend Shorts, PodcastAI sends your request and clip details, including titles and summaries, to Anthropic and OpenAI. An AI model run by Anthropic selects the Shorts and explains each choice. An OpenAI model checks those recommendations.

When PodcastAI transcribes an episode, it sends the audio to Deepgram, whose speech recognition model writes the transcript.

## Your data

- The plugin connects only to PodcastAI, at `https://app.podcastai.com`. It holds no password or key, and runs no code on your computer.
- PodcastAI receives what your assistant sends to do your work, such as a new title, a transcript search or the words of a post. Posts you approve go to the social accounts you connected.
- The rest of the plugin is six written guides for your assistant.

## Help

[Help Center](https://podcastai.com/docs/help) · [Privacy Policy](https://podcastai.com/privacy) · [Terms of Service](https://podcastai.com/terms) · help@podcastai.com

The MIT license covers the plugin files. PodcastAI reserves the rights to its name and logo.
