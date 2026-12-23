# Weather Reason support

[iPhone help](https://shinywesley.github.io/weather-reason-support/support.html) · [App privacy](https://shinywesley.github.io/weather-reason-support/privacy.html) · [Subscription terms](https://shinywesley.github.io/weather-reason-support/terms.html)

## Compare local weather records

Use the [Weather Reason maps](https://weatherreason.com/) for current weather and [the daily station archive](https://weatherreason.com/history/) to check totals at nearby airports. Match the date, units and reporting time before comparing locations.

[Open the Columbus station table](https://weatherreason.com/history/columbus-oh/#custom-dates/2026-12-14/2026-12-14) to compare December 14, 2026. John Glenn International recorded 1.96 inches of precipitation and Ohio State University Airport recorded 1.41 inches. The two stations reported at the same cutoff time. The difference was 0.55 inches.

[Browse weather studies and download the data](https://weatherreason.com/research/) for precipitation, snow cover and daylight.

## Connect an assistant

You can use the reports directly or connect Weather Reason to an assistant that supports remote MCP servers. The connector is read-only. It requires no Weather Reason account or API key. Your assistant may require an eligible plan or workspace approval.

1. Open the [assistant setup guide](https://weatherreason.com/ai) and select your assistant. For GitHub Copilot in VS Code, open **Chat: Open Customizations** and choose **MCP Servers** → **Add Server**.
2. For manual setup choose HTTP, enter `https://weatherreason.com/mcp` and use `weather-reason` as the name. Choose no authentication if prompted.
3. Review the endpoint, available tools and [connector privacy details](https://weatherreason.com/ai/privacy) before enabling access.

Try asking “Which Columbus, Ohio airport recorded more precipitation on December 14, 2026?” Compare the answer with the linked table above.

[Connector help](https://weatherreason.com/ai/support) · [VS Code setup instructions](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
