# Contributing to Mera News

You do not need to write code to help.

## Help without code

- **Tell people.** Show Mera News to someone who could use it.
- **Report a bug.** Open an issue in the repository where you saw it. For the phone app, that is [mera-app](https://github.com/Mera-News/mera-app/issues).
- **Correct a translation.** For the app, open an issue in [mera-app](https://github.com/Mera-News/mera-app/issues). Give the language, the screen, the words you see and the words you suggest.
- **Suggest a news source.** Use the [form](https://mera.news/publishers/add). Readers do not need to give an email. You can also add the feed to [mera-news-rss-feeds](https://github.com/Mera-News/mera-news-rss-feeds/blob/master/CONTRIBUTION.md).

## Help with code

**The app, [mera-app](https://github.com/Mera-News/mera-app/blob/main/CONTRIBUTING.md), takes no outside pull requests today.** Open an issue there instead. The logic behind the app is in [mera-news-client](https://github.com/Mera-News/mera-news-client), which does take them.

| To change | Go to |
|---|---|
| how news is picked, chat, or anything the app and the pod share | [mera-news-client](https://github.com/Mera-News/mera-news-client/blob/main/CONTRIBUTING.md) |
| the pod, its website, its AI app tools, or a plugin you want to share | [mera-news-pod](https://github.com/Mera-News/mera-news-pod/blob/main/CONTRIBUTING.md) |
| how feeds are read and searched | [mera-news-data-server](https://github.com/Mera-News/mera-news-data-server/blob/main/CONTRIBUTING.md) |
| how reports of one event are grouped, for the full news server | [mera-news-clustering](https://github.com/Mera-News/mera-news-clustering/blob/main/CONTRIBUTING.md) |
| how encrypted AI requests are relayed | [mera-inference-gateway](https://github.com/Mera-News/mera-inference-gateway/blob/main/CONTRIBUTING.md) |
| the in-app browser | [mera-news-browser](https://github.com/Mera-News/mera-news-browser/blob/main/CONTRIBUTING.md) |
| how article pages are rated for phone readers | [mera-news-reading-check](https://github.com/Mera-News/mera-news-reading-check) |

Read that repository's own contributing file first, where it has one: it says what the repository takes, which branch to use and which terms apply. Where it differs from this page, it decides.

- Bug fixes, accessibility improvements and translation corrections are welcome.
- For anything larger than a small fix, open an issue first, so the direction is agreed before you write code.
- Not accepted: tracking of any kind, and anything new that sends a reader's profile to a server.

## Pull requests

- Keep the change small and test it. Run the checks the repository asks for.
- For a visual change, add screenshots from before and after.
- You may use any tool, as long as you tested the change and understand it.
- Accept the contribution terms by ticking the box in the pull request.

The project owner has the final say on what is merged.

## Contribution terms

A repository's own terms apply where it has them. These terms apply to a repository that has none, such as mera-news-rss-feeds and mera-news-reading-check.

By opening a pull request you confirm that:

1. You wrote the contribution yourself, or you have the right to submit it.
2. If your employer has rights in what you write, you have its permission to contribute.
3. You keep the copyright in your contribution.
4. You grant Mera Labs B.V. a perpetual, worldwide, non-exclusive, royalty-free, irrevocable licence to use, copy, modify, publish, distribute and sublicense your contribution, including under any patent claims of yours that it would otherwise infringe. Mera Labs B.V. may do so as part of this project or of any other Mera Labs product, under this repository's licence or under any other licence terms, commercial ones included.

Tick the box in the pull request to say you agree. A pull request without it is not merged.

To report a vulnerability, follow the [security policy](https://github.com/Mera-News/.github/blob/main/SECURITY.md).
