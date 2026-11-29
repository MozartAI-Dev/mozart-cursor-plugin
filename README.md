# Mozart for Cursor

Make songs with vocals, lyrics and cover art from a prompt in Cursor. Instrumentals, stems, MIDI and mastering are tools on the same MCP server.

This repository holds only the Cursor plugin manifest and setup docs. The server runs at `https://api.mozartai.com/mcp`.

## Set up

1. Install the Mozart plugin from the Cursor Marketplace, or add the server yourself in `~/.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "mozart": {
         "url": "https://api.mozartai.com/mcp"
       }
     }
   }
   ```

2. When Cursor connects, sign in to your Mozart account in the browser window that opens. There is no API key to paste.
3. Check the server is on and its tools are listed, from Cursor's Customize page.

Any Mozart account can connect. Making songs needs a Mozart Creator plan or above.

## Try it

- "Make an upbeat indie pop song about a road trip with friends."
- "Make a lo-fi instrumental for the menu screen of this game and save it to ./assets/audio."
- "Split the first song you just made into stems."

The agent starts the job with `create_song`, checks it with `get_job`, and fetches a download link with `get_download_link`. Songs save privately to your Mozart library.

## Learn more

- Setup for Cursor, Claude, ChatGPT, Claude Code and Codex: https://mozartai.com/developers/mcp
- Guide for Cursor: https://mozartai.com/developers/guides/music-mcp-cursor
- Support: support@mozartai.com
