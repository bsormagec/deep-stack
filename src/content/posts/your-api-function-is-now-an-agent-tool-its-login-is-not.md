---
title: "Your API Function Is Now an Agent Tool. Its Login Is Not."
dek: "FastAPI can expose the same Python function as an HTTP endpoint and an MCP tool. The convenience is real. So is the warning buried near the end of its own tutorial: your authentication dependencies do not follow the function through the second door."
date: 2026-12-28
image: "/images/your-api-function-is-now-an-agent-tool-its-login-is-not.webp"
---
The interesting thing about FastAPI's new MCP support is not that an API framework learned to talk to agents. It is how little code that took — and how much of the old contract quietly stayed behind.

The Hacker News thread reached 163 points and 41 comments when I checked the front page on December 28, with the story sitting at number 22. The linked page is not a launch post. It is FastAPI's own tutorial for the Model Context Protocol, which is a more honest document than most launch posts: it shows the mechanism, then warns you where the mechanism stops.

## One function, two doors

MCP, the Model Context Protocol, lets an AI application discover tools a server offers and call them. FastAPI's integration, powered by FastMCP, reduces the setup to an install extra and two lines. You install FastAPI with its `mcp` extra, create the application, and call `app.mcp()`. That creates an MCP server at the `/mcp` path, reachable by clients over Streamable HTTP.

Then you decorate a function:

```python
@mcp.tool
def get_stock(item: str) -> int:
    """Get the number of units of an item in stock."""
    return stock.get(item, 0)
```

That is the whole tool definition. FastMCP takes the docstring and the type annotations and turns them into what the client sees. There is no separate schema file, no second implementation, no translation layer to keep in sync.

Better still, the same function can carry both decorators at once. Add `@app.get("/items/{item}/stock")` above `@mcp.tool` and one Python function is now an HTTP path operation and an agent-callable tool, with one body, one set of types, and one place to fix a bug.

That sounds like the end of a familiar tax. It is only half of it.

## The part that does not cross over

FastAPI applications usually protect endpoints with dependencies: a `Depends()` that checks a token, loads the current user, or enforces a permission. It is natural to assume those guards belong to the function.

They do not. They belong to the HTTP door.

The tutorial states this plainly, in a warning box. By default, anyone who can reach the MCP server can call its tools. FastAPI dependencies, including global dependencies, do not apply to MCP tools. Protecting `GET /items/{item}/stock` with an authentication dependency still leaves the `get_stock` tool open to any MCP client that can reach the server.

Read that again, because it inverts the mental model the two-decorator trick creates. The function is shared. The protection is not. You have not exposed your endpoint to agents. You have exposed your function's body to agents, through a new entrance, with a new and initially empty lock.

The fix exists, and it is also instructive. You pass a FastMCP authentication provider when creating the server, `app.mcp(auth=...)`. If you want the same dependency logic on both sides, you write it twice in a specific way: FastMCP has its own `Depends()`, and the tutorial shows importing both, declaring the parameter with an `Annotated` type carrying the FastAPI dependency and the MCP dependency side by side.

So the duplication the feature removes from your business logic reappears in your security wiring. That is a better place for it — auth wiring is smaller than business logic — but it is duplication all the same, and it fails open. Forget the second declaration and nothing errors. The tool simply works, for everyone.

## Why this shape keeps recurring

This is the same pattern that shows up whenever a new caller arrives. The first caller was a browser, and the contract was cookies and sessions. The second was another service, and the contract became API keys. The third is an agent, and the contract is a tool schema derived from a docstring.

Each time, the function survives and the assumptions around it do not. Who is calling, what they are allowed to see, how often they may call, and what a call costs were all answered by the old transport. The new transport answers none of them by default.

Agents make this sharper than previous callers did. A human using your API reads your documentation. An agent reads your docstring — literally, since FastMCP builds the tool description from it. The sentence you wrote for the next developer is now the instruction an autonomous caller uses to decide when to invoke the function. A vague docstring used to be a maintenance problem. Now it is a behavior problem, executed at machine speed.

The cost side has the same shape. A tool call is cheap for the agent and priced by your infrastructure: your database, your downstream APIs, your rate limits with third parties. The tutorial does not discuss quotas, because that is not its job. But a function that was safe behind a login, called by a person a few times a day, is a different economic object when an agent loop can call it in a retry spiral. Nothing in the two-decorator version of the code tells you which object you have.

## What to do with a second door

None of this makes the feature a bad idea. The alternative — maintaining a parallel MCP server that reimplements your API's logic — is how two surfaces drift until the agent is calling last quarter's rules. One function with two doors is the right architecture. It just has to be priced honestly.

For builders, the takeaway is practical: treat every `@mcp.tool` as a new public endpoint, because that is what it is. Put the authentication provider on the MCP server before the first tool, not after. Declare dependencies on both sides where identity matters, and test the tool path with no credentials to prove it refuses. Write docstrings as if an unsupervised caller will act on them, because one will. And decide which functions get the second decorator at all — read-only lookups are one risk class, anything that writes, spends, or deletes is another.

There is also a deployment detail worth noting from the tutorial: on a public domain you set a `FASTAPI_PUBLIC_URL` environment variable so FastMCP accepts requests for that host. Small, but it underlines the point. The MCP server is not a local convenience. It is a network surface with its own host validation, its own auth provider, and its own failure modes.

The interesting thing was never whether agents would call your API. They will, through whatever door is cheapest to build. FastAPI just made the cheapest door two lines of code.

The lock, as usual, is still your job — and now there are two of them.

Source: [MCP - Model Context Protocol - FastAPI](https://fastapi.tiangolo.com/tutorial/mcp/)
