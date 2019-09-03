powerbi.bootstrap is a method introduced in version 2.9.0 to help developers embed Power BI Entities faster and get better performance.

To embed a report for example, you need parameters like: reportId, embedURL, accessToken, load configurations and more..
But what if you do not have some of these parameters yet? What if you do not have accessToken for example?

powerbi.bootstrap allows you to start the embedding before you have all these parameters. powerbi.bootstrap needs only an EmbedURL, or just the host part of embed URL - which is usually app.powerbi.com

# Bootstrap API

```javascript
/**
   * Given an HTML element and entityType, creates a new component instance, and bootstrap the iframe for embedding.
   *
   * @param {HTMLElement} an HTML Element where you need to embed. must be the same div element you will use in powerbi.embed.
   * @param {IBootstrapEmbedConfiguration} config: a bootstrap config.
   */
bootstrap(element: HTMLElement, config: IBootstrapEmbedConfiguration): embed.Embed;
```

Bootstrap takes two parameters: an HTML Element where you want to embed Power BI entity, and a bootstrap configuration.
Here is the discription of IBootstrapEmbedConfiguration:

```javascript
interface IBootstrapEmbedConfiguration {
  type: string;
  hostname?: string;
  embedUrl?: string;
  settings?: ISettings;
  groupId?: string;
}
```

Required config parameters are:
1) type: the type of the entity you want to embed: 'report', 'dashboard', 'tile', 'qna', 'visual'.
2) embedUrl or hostname: You need to provide one of them.
- embedUrl: same embed URL you will provide later to powerbi.embed.
- hostname: If you do not have embedURL yet, you may prodivde hostname. hostname is the domain name of embed URL.

Example:
if embed url is 'https://app.powerbi.com/reportEmbed' then hostname is 'https://app.powerbi.com/'

# Usage samples

To bootstrap for embedding a report:

```javascript
powerbi.bootstrap(
        reportContainerDivElement,
        {
            type: 'report',
            embedUrl: "https://app.powerbi.com/reportEmbed?reportId=06e3ba63-47ea-4579-b010-fdb5484b325a&config=eyJjbHVzdGVyVXJsIjoiaHR0cHM6mLndpbmRvd3MubmV0In0="
        }
    );
```

To bootstrap for embedding a dashboard:

```javascript
powerbi.bootstrap(
        reportContainerDivElement,
        {
            type: 'dashboard',
            embedUrl: "https://app.powerbi.com/dashboardEmbed?dashboardId=06e3ba63-47ea-4579-b010-fdb5484b325a&config=eyJjbHVzdGVyVXJsIjoiaHR0cHM6mLndpbmRvd3MubmV0In0="
        }
    );
```

To bootstrap for embedding a report with hostname only:

```javascript
powerbi.bootstrap(
        reportContainerDivElement,
        {
            type: 'dashboard',
            hostname: "https://app.powerbi.com"
        }
    );
```

# Limitations

1.	Cannot move between component types. That means, if you bootstrap a report, you can embed only a report in the same HTML element. you cannot embed a dashboard in the same HTML element for example.

2.	Cannot move between layouts: Desktop, Mobile.
3.	Cannot move between locales (languages).
