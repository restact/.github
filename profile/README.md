## A web you can shape

[REST:ACT](https://restact.org/) is an open, experimental HTTP protocol that lets people add features to the web apps they use.

Most apps let you edit your data. To change what the app does with it, you often have to ask a developer and wait for a new release.

With REST:ACT, the site can let you attach a small program called a **verb** to a web resource while the app is running. The site controls who can change the program and what it can do.

Suppose your team wants older issues to move up the queue. You can write a ranking rule, attach it to the issue list, and share its URL with your team. The issue tracker and your triage bot can both call that URL. If you change the rule, both use the new version the next time they ask for the list.

### Try it yourself

[Open the issue tracker demo](https://restact.org/issues/?implement=122) at feature request #122. Give older issues extra points and see how the order changes.

To build your own feature, [run the Rust server locally](https://restact.org/start/) or [add REST:ACT to an Express or Hono app](https://restact.org/start/app/).

[Read the specification](https://restact.org/spec/) · [Join the discussion](https://github.com/restact/restact/discussions) · [Propose a change](https://github.com/restact/restact/blob/main/README.md#contributing)
