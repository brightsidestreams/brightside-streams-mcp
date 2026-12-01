<p align="center"><img src="logo.png" width="96" alt="BrightSide Streams logo"></p>

<h1 align="center">BrightSide Streams MCP server</h1>

<p align="center"><b>Edit your podcast from your own AI.</b><br>
Connect Claude, ChatGPT, Codex, Cursor or any app that speaks MCP to BrightSide Streams, the video recorder and editor for podcasters, and let your AI make the clips, captions and edits for you.</p>

<p align="center"><a href="https://brightsidestreams.com">Website</a> · <a href="https://brightsidestreams.com/connect">Connect your AI</a> · <a href="https://brightsidestreams.com/pricing">Pricing</a></p>

![The Pro view: AI editors working on a vertical clip](pro-view.jpg)

## What it does

BrightSide Streams records your show with remote guests, goes live to every platform at once, edits it, and posts it. This server gives your AI assistant the same tools you have in the studio:

- **Make clips**: turn a long episode into short vertical clips with captions, a hook, b-roll and name tags.
- **Edit by talking**: "cut the first two minutes", "bigger captions", "add a title at 0:30". Every edit is saved as a version you can undo.
- **Find moments**: search the transcript for the best takes and turn them into clips.
- **Styles and covers**: apply a caption style or a saved look, write titles, descriptions and covers.
- **Publish and post**: publish the episode and post clips when you approve them.
- **Your library**: list episodes, transcripts, clips, versions and posting destinations.

## Connect

The server is hosted. There is nothing to install.

- **Server URL:** `https://brightsidestreams.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with your BrightSide Streams account (the first connection opens a sign-in page)

**Claude:** find BrightSide Streams in the Claude connector directory, or add a custom connector with the URL above.

**ChatGPT:** add BrightSide Streams as a plugin or custom connector with the URL above, then sign in.

**Codex, Cursor and other MCP apps:** add a remote MCP server with the URL above. Step-by-step guides: <https://brightsidestreams.com/connect>

A free account includes free studio minutes to try it.

## Screenshots

| | |
|---|---|
| ![AI auto mode editing on the timeline](ai-auto-edit.jpg) | ![A finished edit](finished-edit.jpg) |
| ![Edit by the transcript](edit-by-transcript.jpg) | ![Caption styles](captions.jpg) |

![The studio home](studio.jpg)

## About this repository

This repository holds the public listing for the hosted server: this README, the screenshots and `server.json` for the MCP Registry. The server itself runs at brightsidestreams.com and its source is not published here.

Questions: support@brightsidestreams.com

BrightSide Streams is made by BrightSide Media LLC.
