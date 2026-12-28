<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mera-News/.github/main/profile/assets/header-dark.png">
  <img alt="Mera News: a reader's facts in the phone app, next to the pod's website on a computer with a column of picked stories for each fact" src="https://raw.githubusercontent.com/Mera-News/.github/main/profile/assets/header-light.png">
</picture>

Mera News picks the news that matters to your life from the RSS feeds that publishers publish, and gives a short reason for each pick. It shows the headline and a link to the publisher, and does not summarise articles.

| I want to | Start with |
|---|---|
| use the app, or help improve it | [mera-app](https://github.com/Mera-News/mera-app) |
| run Mera News myself, or write a plugin | [mera-news-pod](https://github.com/Mera-News/mera-news-pod) |
| change how news is picked | [mera-news-client](https://github.com/Mera-News/mera-news-client) |
| check how my news site reads on a phone | [mera-news-reading-check](https://github.com/Mera-News/mera-news-reading-check) |

## Use or improve the app

**[mera-app](https://github.com/Mera-News/mera-app)** is Mera News for iPhone and Android.

[![Download on the App Store](https://img.shields.io/badge/App%20Store-Download-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/mera-news/id6754119677)
[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-Download-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.mera.news)

The Free plan has the stories you follow, headlines and Explore. A feed picked for you and chat with Mera, the assistant, need a paid plan. Every account can try both free for 30 days.

## Run it yourself

**[mera-news-pod](https://github.com/Mera-News/mera-news-pod)** is Mera News on your own computer, for one person. You see your news through plugins, which are in the same repository. One command installs the pod with two of them: a website, and an MCP server for your AI app. Use either or both, or write your own from the starter.

On macOS and Linux:

```
curl -fsSL https://mera.news/install.sh | sh
```

On Windows, in PowerShell:

```
irm https://mera.news/install.ps1 | iex
```

Linux and Windows need a 64-bit Intel or AMD processor. The pod is in development, and the phone app cannot connect to it today. The one-command setup doesn't group stories yet. Help is welcome.

## Something else

| I want to | Go to |
|---|---|
| report a bug or a wrong translation in the app | [the app's issues](https://github.com/Mera-News/mera-app/issues) |
| change the code | [mera-news-client](https://github.com/Mera-News/mera-news-client) for how the app and the pod pick news, [mera-news-pod](https://github.com/Mera-News/mera-news-pod) for the pod and its plugins. The app itself takes no outside pull requests today. |
| write a plugin | [the starter plugin](https://github.com/Mera-News/mera-news-pod/tree/main/plugins/starter), with the [plugin guide](https://github.com/Mera-News/mera-news-pod/blob/main/docs/plugins.md) |
| run only the news server | [mera-news-data-server](https://github.com/Mera-News/mera-news-data-server) |
| suggest a news source | [the form on mera.news](https://mera.news/publishers/add), or [mera-news-rss-feeds](https://github.com/Mera-News/mera-news-rss-feeds) |

## The list of news sources

**[mera-news-rss-feeds](https://github.com/Mera-News/mera-news-rss-feeds)** is the public list of news feeds behind Mera News: thousands of publications, sorted by country. Anyone can read it, use it in another project, or add a source that is missing.

## The parts

The app and the pod are built from these. You do not need them to use either one.

- [mera-news-client](https://github.com/Mera-News/mera-news-client): the logic the app and the pod share
- [mera-news-data-server](https://github.com/Mera-News/mera-news-data-server): the news server, which reads publishers' RSS feeds
- [mera-news-clustering](https://github.com/Mera-News/mera-news-clustering): groups reports of the same event into one story. An optional extra for people who run the full news server
- [mera-inference-gateway](https://github.com/Mera-News/mera-inference-gateway): the gateway that relays the app's encrypted AI requests
- [mera-news-browser](https://github.com/Mera-News/mera-news-browser): the app's in-app browser

One more tool stands on its own: [mera-news-reading-check](https://github.com/Mera-News/mera-news-reading-check) opens a news article the way a phone reader would and rates how easy the page is to read. It is for publishers.

Accounts, billing, notifications, the app's own API and the admin board are private.

## Contributing

You can help without writing code. Start with the [contributing guide](https://github.com/Mera-News/.github/blob/main/CONTRIBUTING.md).

## Support and community

Readers talk in [r/MeraNews](https://www.reddit.com/r/MeraNews/). Questions about the code or a pod go to [Discussions](https://github.com/Mera-News/.github/discussions). For anything private, email contact@mera.news.

## Follow Mera News

- [LinkedIn](https://www.linkedin.com/company/mera-labs-b-v/)
- [Instagram](https://www.instagram.com/mera_news_nl)
- [X](https://x.com/meranewsnl)
- [YouTube](https://www.youtube.com/@MeraLabsBV)
- [r/MeraNews on Reddit](https://www.reddit.com/r/MeraNews/)

Mera News is made by [Abhijeet Chakraborty](https://www.linkedin.com/in/abhijeet1403/), founder of Mera Labs in Amsterdam.

## Security

Please do not report a vulnerability in a public issue. Email contact@mera.news and read the [security policy](https://github.com/Mera-News/.github/blob/main/SECURITY.md).

## Licence

All of Mera News's public code is open source under AGPL-3.0. The list of news sources is freer still, so anyone can use it in any project; see its [notice](https://github.com/Mera-News/mera-news-rss-feeds/blob/master/NOTICE.md). The licences do not cover the Mera News name and logos. The name is filed as an EU trademark and is not registered.
