<p align="center">
    <a href="https://follow.lazybittu.workers.dev/dashboard" target="_blank">
        <img src="https://img.shields.io/badge/Dashboard-8A2BE2?style=for-the-badge&labelColor=232925" />
    </a>
</p>

You can log into the [dashboard](https://follow.lazybittu.workers.dev/dashboard) to add up to three webhooks to your account. This allows you to automate your workflow or receive real-time notifications whenever you gain or lose a follower.

Any and all webhooks are accepted. If your URL does not match one of the built-in providers listed below, the system will send a raw JSON payload.

Dashboard url: https://follow.lazybittu.workers.dev/dashboard

>[!IMPORTANT]
>Auth & Privacy: Login uses GitHub OAuth. Tokens are stored in Cloudflare D1 strictly for follower tracking and can be removed anytime in Settings.

### Raw Webhook Payload
This is the standard format sent to custom endpoints:

```json
{
    "user": "bittu5134",
    "id": 149223638,
    "gained": true
}
```
* `user`: The GitHub username of the follower.
* `id`: The unique GitHub ID of the user.
* `gained`: A boolean value (`true` for a new follower, `false` for an unfollow).

### Built-in Support
The system automatically detects and formats the payload for the following platforms based on the URL provided:

| Platform | URL Pattern Required | Payload Type |
| :--- | :--- | :--- |
| **Discord** | `discord.com/api/webhooks/...` | Rich Embed with avatar and colors. |
| **Slack** | `hooks.slack.com/services/...` | Block Kit message with context and images. |
| **Telegram** | `api.telegram.org/bot<token>/sendMessage?chat_id=<id>` | HTML formatted message. |
| **MS Teams** | `webhook.office.com/...` | Adaptive Card (v1.4) with profile actions. |
| **GitHub** | `api.github.com/repos/<user>/<repo>/dispatches` | Repository Dispatch event. |

> [!NOTE]
> For **GitHub Dispatch**, your OAuth token is automatically handled by the system. You only need to provide the correct repository dispatch URL.

### GitHub Actions Integration
If you use the GitHub Dispatch webhook, you can trigger specific workflows in your repository. Use the following example to get started:

**`.github/workflows/follow-event.yml`**
```yaml
name: Follower Event Listener
on:
  repository_dispatch:
    types: [follow]

jobs:
  log_event:
    runs-on: ubuntu-latest
    steps:
      - name: Process Event
        run: |
          echo "User: ${{ github.event.client_payload.user }}"
          echo "Event: ${{ github.event.client_payload.gained == true && 'New Follow' || 'Unfollow' }}"
```

