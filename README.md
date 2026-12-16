# GPT TV prompt

The exact prompt that GPT-6.3 Astra got in Codex to make our 3D retro-TV reel, entirely in code, in one run with no follow-up prompts.

From the @techonomics.in reel: "Ye video camera se nahi bana, editor se bhi nahi."

## How to use it

1. Install Codex. You need a ChatGPT plan.
2. Make an empty folder and put [`BRIEF.md`](BRIEF.md) in it.
3. Open Codex in that folder and type:

   ```
   Read BRIEF.md and do what it asks.
   ```

4. Wait. It writes its own renderer and music, and saves the video to `out/gpt-tv.mp4`.

## Make it yours

- Change the words in **Shots** (NO / CAMERA, NO EDITOR, JUST CODE, ONE PROMPT, GPT-6.3 ASTRA, COMMENT G P T) to your own message.
- The "Suggested stack" line describes the Mac we used. Change it to your machine, or delete it.
- Keep the "Done means" list, so it checks its own stills before finishing.

It takes a while to render. In our run, the AI skipped Remotion and wrote its own 3D renderer in C++.
