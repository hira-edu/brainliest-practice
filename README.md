# Brainliest Practice

This is the public connector package for integration testing. Availability depends on the server rollout and review by each host.

The connector opens Brainliest’s interactive player inside a compatible MCP Apps chat. It contains only setup metadata and instructions. Brainliest hosts the server, questions and answer checks. The player calculates your score in the chat.

## Connect

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=brainliest-practice&config=%7B%22url%22%3A%22https%3A%2F%2Fbrainliest.com%2Fapi%2Fpractice%2Fmcp%2Fv1%2Fapp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) · [Email Brainliest support](mailto:support@brainliest.com)

The install link adds only the public remote server. It grants no automatic tool approvals.

Choose the public repository in a host that supports Agent Plugins and remote MCP Apps, or add the following server as a Streamable HTTP connection with no authentication.

```text
https://brainliest.com/api/practice/mcp/v1/app
```

Use a host with sandboxed MCP Apps and app-only tool calls enabled. In Kiro, use Crew with Kiro Agent. A tool list alone does not mean the chat can display a player. Availability depends on your host and its settings.

## Try a quiz

Ask “ATI fundamentals practice test”, “Give me 15 measurement and charting math questions” or “Quiz me on percentages with 20 questions”. The first question should appear in the chat and identify Brainliest. Select an answer, check it, read the explanation, move to the next item and finish. Retry the missed questions without leaving the chat. If only text appears, verify that your host renders MCP Apps and allows app-only tool calls.

Choose **10 more**, **15 more** or **20 more** in the results to continue on the same subject. Or ask for “more” in the conversation. When there are too few unused questions, choose a smaller available length or explicitly reshuffle. Only first checks count toward the overall score. Retries have separate results.

All three lengths are free on topics with enough suitable original questions. The player labels the scope of score history. Where both conversation and learner hints and tab storage are available, summaries can continue within that chat in the same tab. Otherwise they stay in the player. Reloading may clear progress. Brainliest may keep an anonymous position code for one hour to handle retries and continuation. New chats can repeat items. The host forwards the subject, set length, question number, version and selected option numbers or reveal request to Brainliest. Keep personal details, passwords and patient information out of requests. The host may retain chat and tool activity under its own policies.

## Terms of use

Brainliest permits use of this connector to access and display the branded player for independent practice. Keep Brainliest attribution visible. No ownership transfers. This permission does not authorize copying the question bank, redistributing exercises, rebranding the player or claiming authorship. The original exercises are independent study material and are not official exam questions or medical advice.

[Privacy](https://brainliest.com/legal/privacy) · [Terms](https://brainliest.com/legal/terms) · [Help](https://brainliest.com/contact)

