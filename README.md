# Adal Cloud for Cursor

Give your agent a public HTTPS endpoint for receiving webhooks and other HTTP requests. The agent can inspect incoming requests, including headers and bodies. It can also send HTTP requests and check their delivery.

## Connect

1. Clone or download this repository.
2. In Cursor, open **Customize → Plugins → Import from Disk** and select the repository folder.
3. Open Cursor's MCP settings, connect **adal-cloud**, and sign in to Adal Cloud when prompted.

The plugin connects to `https://mcp.adal.cloud/mcp` over Streamable HTTP and uses OAuth. You can also [configure the remote MCP server directly](https://cursor.com/docs/mcp). To send requests, allow Outbound access when you sign in. If you connected earlier, sign in again to add it.

## MCP tools

| Tool | What it does |
| --- | --- |
| `list_regions` | Lists available Inbound regions and the UUIDs used when creating an endpoint. |
| `list_servers` | Lists your Inbound endpoints, with optional region filtering and pagination. |
| `get_server` | Reads an endpoint's HTTPS URL, settings, and regional synchronization status. |
| `create_server` | Creates a persistent Inbound endpoint with an assigned public HTTPS URL. |
| `update_server` | Updates selected settings, such as accepted methods, filters, or the response. The URL and region stay the same. |
| `delete_server` | Permanently removes the specified endpoint. Check the exact Server and confirm deletion when asked. A Router reference blocks deletion. The URL stops receiving webhooks after regional synchronization. |
| `list_requests` | Searches webhook history by endpoint, region, time range, or status and returns request IDs. |
| `get_request` | Reads a saved HTTP snapshot, including method, path, query, sender, headers, trailers, and up to 1 MiB of body preview when available. |
| `get_request_body` | Reads the complete saved body or a byte range, as UTF-8 text or base64. |
| `start_webhook_watch` | Gets the starting cursor for new events on one endpoint. |
| `wait_for_webhooks` | Returns up to 50 newer journal records and the next cursor. A call can wait up to 20 seconds. |
| `get_traffic_balance` | Reads the account's traffic balance and the next free reset. It performs no financial action. |
| `list_outbound_regions` | Lists regions available for sending. |
| `get_outbound_settings` | Reads the default region, attempt limit and response storage setting. |
| `update_outbound_settings` | Changes those defaults for future requests. |
| `fetch_outbound_url` | Sends a GET, HEAD or OPTIONS request. The recipient may still charge for it or change data. |
| `send_outbound_request` | Sends a POST, PUT, PATCH or DELETE request, which can change data at the recipient. |
| `wait_for_outbound_result` | Follows a sent request without sending it again. |
| `list_outbound_requests` | Searches the history of sent requests. |
| `get_outbound_request` | Reads a sent request, its attempts and body previews. |
| `get_outbound_request_body` | Reads the saved request body or a byte range. |
| `get_outbound_response_body` | Reads a saved response body or a byte range. |
| `get_outbound_diagnostics` | Reads network events, timings and headers for one attempt. |

## Try it

Ask your agent to create an Adal Cloud Inbound Server for testing webhooks. Send a test POST to the HTTPS URL it returns, then ask the agent to show the latest request.

Adal Cloud includes a recurring free traffic allowance. Additional traffic is available as an optional purchase through Adal Cloud.

[Setup guide](https://adal.cloud/en/docs/mcp/quickstart) · [Terms of Service](https://adal.cloud/terms-of-service)
