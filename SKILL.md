---
name: publicable-content-studio
description: "Publicable. Planea, escribe y produce contenido para redes de cualquier marca: publicaciones, carruseles, reels, historias, explicativos, anuncios y guiones de voz en off. Sigue tu guía de marca, verifica datos y entrega las láminas como imágenes con el texto listo para pegar. Úsalo cuando necesites contenido social terminado."
license: Apache-2.0
metadata:
  version: "1.0.0"
  author: Sintérgica AI
  repository: https://github.com/Sintergica-AI/publicable-content-studio
---

# Publicable: Content Studio

> Contenido listo para publicar.

## When to use

- When the user asks for a post, a caption, a carousel, a reel or story script, an explainer, an announcement,
  a date or celebration post, a storyboard or a voice-over.
- When the user asks for a content plan or a series for one brand.
- Not for a web page or an interface (use a design skill), or for paid ad strategy and budgets.

## Tools by agent

This skill names actions, not tools. Use whatever your agent has for each one:

| Action | In Kaná | In other agents |
| --- | --- | --- |
| Ask the user | `ask_user` | Ask in the chat and wait for the answer |
| Check a fact | `web_search` | Web search or fetch tool; if there is none, mark the fact "not confirmed" |
| Preview and export slides | `html_preview` and the Design page | A headless browser (for example Playwright) that screenshots each `#sN` at its exact size |
| Generate images, video, voice, music | `lattice_image`, `lattice_video`, `lattice_speech`, `lattice_music` | Installed plugin or MCP tools (Higgsfield, ElevenLabs, Magnific…) |
| Get a cost before generating | `lattice_quote` | The cost or quote tool of the plugin |
| Deliver files | `attach_files_to_response` | Attach the files or list their paths |

In Kaná, `kana.tool_search` does not list plugin tools: check the plugin's own tools.

## Inputs

1. **The brand.** In this order:
   - A `DESIGN.md` or brand guide in the workspace or the agent's library. Read it first. When it disagrees
     with this skill, the brand guide wins.
   - Brand files the user uploads: logo, fonts, colors, photos, mascot, icons.
   - With no brand, ask once for: name, one line on what the brand does, audience, two or three colors, and
     the tone. Write the answers to `DESIGN.md` so later pieces reuse them.
2. **The piece.** Platform, format, goal and the one action the reader must take. If the goal is not clear,
   ask one question: what must a reader do after this piece?
3. **The facts.** Numbers, dates, names, titles and news. Check each recent fact with a web search on the day
   of the work. Mark a fact you cannot confirm as "not confirmed".

## Decide before you design

1. **Voice.** Pick one from the brand guide. With none, use: clear, warm, concrete, no hype.
2. **Pillar.** Educate, raise awareness, show (demo or case), sell, community, opinion or alert. Keep at least
   70% of a plan to pieces that help a reader who never buys. Show and sell together are at most 30%.
3. **Hook.** Combine at least two of: use, curiosity, emotion, identity, conversation, protection.
4. **Length.** Choose by complexity, not by space:
   - 4 slides, one idea: hook, the idea with an analogy, why it matters or what to do, close with the action.
   - 7 slides, an idea with context: hook, what is happening, the concept, how it works, what a person does,
     what a business does, close.
   - 9 slides, from zero: hook, everyday problem, concept, three parts, a real case in steps, depth, myth or
     difference, limits or safety, close.

## Formats

| Format | Size in px | Safe area |
| --- | --- | --- |
| Feed portrait | 1080 x 1350 | 80 margins |
| Square | 1080 x 1080 | 80 margins |
| Story or reel | 1080 x 1920 | keep 250 top and 340 bottom free |
| Landscape video | 1920 x 1080 | 80 margins |
| Link preview | 1200 x 627 | 60 margins |

## Slides

1. Build each slide as one `<section class="slide" id="sN">` at the exact size, in one HTML file in a
   workspace folder named for the piece. Give `.slide` its `width` and `height` in px in the CSS, keep all
   slides visible one after the other, and use no script. Load the brand fonts from the workspace with
   `@font-face`. With no brand fonts, use system fonts. In Kaná, also put
   `<meta name="kana-piece" content="carousel">` in the `<head>`: the Design page reads it to show each frame,
   its safe area and the PNG export.
2. One idea per slide. Each slide must read as a single screenshot.
3. Put the slide number, such as `02 / 07`, in one corner, and a swipe cue on every slide except the last.
4. Body text at least 28 px; headlines 72 to 110 px. One color accent per headline.
5. Cover and close carry the brand color; inside slides stay plain.
6. Use the logo, mascot and icons the user gave. Do not draw or generate a version of them.
7. Render the page and check it: fix overflow, cut text and contrast below 4.5:1. Export each slide as a PNG
   at its exact size. Then make one contact sheet of all slides and review it before delivery.
8. Never ask an image model to write the text of a slide. Put text in HTML over the image.

## Images, video and voice

- Use the image, video and voice tools that are available (see "Tools by agent").
- Before each paid generation, get the cost and ask the user to approve the amount. Explore at low quality;
  make the final version only from the approved draft.
- Do not generate the logo, the mascot, existing icons, text, numbers, charts with data, or real faces.
- Voice-over: about 2.5 words per second (45 s is about 110 words), sentences of 20 words or fewer, numbers
  and acronyms written as spoken. Make one audio file per scene. Always add captions.

## Reels and video

1. Brief, script, storyboard, assets, voice, animation, edit, music and mix, captions, export, check.
2. Hook in the first 2 seconds with text on the first frame. A change every 1.5 to 3 seconds. Logo only at
   the end, at most 2 seconds.
3. Storyboard panels: scene, time, shot type, visual, audio. One action per shot.
4. Mix: voice near -16 LUFS, music 18 to 22 dB under the voice, master at -14 LUFS and -1 dBTP peak.
5. Captions: at most 2 lines of about 32 characters, inside the safe area.
6. Export 1080 x 1920, 30 fps, H.264, AAC.

## Writing

- Effect before cause. One everyday analogy per concept. One real example. Explain or remove jargon.
- Lead with the result. Close with what the reader can do.
- One call to action per piece.
- Write in the user's language and region. Use that language's punctuation.
- Do not use hype words such as magic, revolutionary or disruptive.
- Never name a customer, a price or a result that the user did not approve.
- Awareness pieces inform without fear, always say what to do, never expose a victim, and end with an
  official resource.

| Platform | Length of the post copy |
| --- | --- |
| LinkedIn | 1,000 to 1,500 characters; a stance in the first line, a question at the end |
| Instagram | 600 to 1,200 characters; a short list, a save or share action |
| TikTok and Reels | 100 to 300 characters |
| Facebook | 400 to 900 characters |
| X | up to 280 characters |

Post copy: hook in one line, context in one or two sentences, three to five points, a closing line, one call
to action, four to seven hashtags. The copy sums up the carousel; it does not repeat it.

## Output

- The slides as PNG images, in order.
- The post copy as plain text, ready to paste.
- For a reel: the script with times, the storyboard, and the audio and video files that you made.
- A short list of the facts you checked, with the source, and the facts marked "not confirmed".

## Approvals and stop conditions

- Ask before each paid generation, with its cost.
- Do not publish or schedule a post. Give the files and the copy; the user posts them.
- Stop and ask when the brand guide and the request disagree on a rule that the guide marks as fixed.

## Check before delivery

- Voice, pillar, length and format are the ones you chose.
- Brand colors, fonts and logo come from the brand guide; one accent.
- The hook reads in 2 seconds; one idea per slide; one call to action.
- Facts, dates, names and titles are checked; the rest is marked "not confirmed".
- No generated logo, mascot, text or real face.
- You reviewed the rendered contact sheet.
