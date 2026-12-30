 FreePixelStudio
Hey there, welcome to FreePixelStudio 🏢👾
I built FreePixelStudio as a solo dev — originally just for myself, because I wanted a way to vibe-code mini-games and handy tools on the go from my phone (by typing or just using my voice), without getting hit by expensive subscriptions or strict platform limits.

To be completely transparent: this current version is just the beginning. It's a raw, experimental workspace that I'm actively expanding, and I wanted to share it with the indie and modding community instead of keeping it sitting on my drive.

🤔 Let's keep it real about AI & Browser limits (Important!)
This studio runs on a BYOK (Bring Your Own Key) model — meaning there are no hidden server costs for you or me, and your keys never leave your browser.
However, you should know what to expect right now:
With Free-Tier API Keys (like Google AI Studio, Groq, or OpenRouter :free): You can build for free all day long, but free models have strict token and context limits. They are great for small text-RPGs, calculators, simple arcade mini-games, SVG graphics, and prototyping — they will not magically build a massive, complex game in one go.For heavy-duty apps, larger tools, or complex games: You will need to plug in your own paid/higher-tier API keys (or custom endpoints) that go beyond free-tier limits. Think of FreePixelStudio as the engine and office wrapper — the raw horsepower comes from the keys you bring.
🗣️ Text-to-Speech (TTS) Voices: The studio uses your browser's built-in speechSynthesis API so it stays 100% free without paid voice APIs. Because of this, the voices currently sound quite old-school/robotic, and depending on your device, OS, or browser restrictions (like silent mode or embedded iframes), voice output can occasionally cut out or fail completely. Everything is always readable in the logs, though!

🛠️ What's actually inside right now
⌨️ & 🎙️ Flexible Text & Voice Control:

Type your instructions directly into the quick text box anytime, or switch on the hands-free continuous microphone ("Start now", "Stop", "Note: ...", "Open it when it's done"). Built Mobile-First so you don't have to wrestle with tiny code editors on a phone screen.
👾 3 Interactive 16-Bit Rooms & Specialized Roles:Boss Office: Chat with Mira, my technical feasibility analyst. I specifically prompted her not to be a blind "yes-man" — she analyzes whether your idea is actually doable with your current models and breaks it down into realistic steps before handing specs to the team.Creative & Planning: An Architect to turn casual ideas into technical specs and a Graphic Designer for cleanSVGs and pixel assets.Dev & QA Lab:Linus writes the code (and automatically adds mobile touch buttons to games), Grace tests the build, and the autonomous Bug-Hunter scans and patches existing projects on command.⚡ 6-Provider Cascade & Passive Night-Shift: Chain up to 6 free-tier providers together with automatic rate-limit cooldowns, a built-in prompt calculator, and a Passive Project Mode that builds things step-by-step in the background.
🖥️ Integrated PixelOS Desktop: Click your boss PC to open PixelOS, featuring a live playable iframeBuild Monitor, a Project Archive that saves all your builds, and a built-in Notepad.
🔓 Open Modding (Export & Import): Want to tweak the studio itself? Use the "Rebuild Office" mode to modify the code live in your browser, export your custom studio as a single .html file (your API keys are automatically stripped out), and trade or import community patches with one click. 

💬 Feedback & What's Next
Since I'm doing this solo and this is v1, things might still have rough edges here and there. If you run into bugs, have ideas for new features, or build something cool with it, drop a comment below — I'd genuinely love to hear what you think!
