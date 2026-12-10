<a href="https://sundarshahithakuri.com.np/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" alt="Sundar Shahi Thakuri. Co-founder, builder and engineering lead. 8+ years in production SaaS." width="100%">
  </picture>
</a>

I co-found software products and build them myself, from the first commit to the on-call rota. That's 8+ years of production SaaS so far: cloud telephony at KrispCall, AI storytelling at SparkTales, coastal shipping at Keelspot, and a few products I co-founded. The newest one is in stealth.

I think like a founder and build like an engineer. I own the hard calls: the architecture, the trade-offs, what we build and what we leave out. Then I lead the build, running AI agents in parallel the way an engineering lead runs a team. Every change passes my review, and nothing ships until a test proves it works. That's how one builder ships what used to take a whole team.

The tools below came out of that work. Each one exists because my agents or my servers needed it and nothing good enough was around.

**Rust**

- **[pdfblaze](https://github.com/sundarshahi/pdfblaze)**: HTML and CSS to PDF, printed the way Chrome prints it, without shipping Chrome.
- **[ocrblaze](https://github.com/sundarshahi/ocrblaze)**: PaddleOCR PP-OCRv5 with the same output as RapidOCR, in a quarter of the memory.
- **[turbonnx](https://github.com/sundarshahi/turbonnx)**: ONNX models and LLMs on CPU in pure Rust. No C++, no ONNX Runtime to ship.
- **[embedblaze](https://github.com/sundarshahi/embedblaze)**: a private text-embedding service that runs on CPU and never logs your text.
- **[parda](https://github.com/sundarshahi/parda)**: a local proxy that hides your keys and customer data from AI coding agents, then puts them back in the answer.
- **[bughunt](https://github.com/sundarshahi/bughunt)**: reads the code, attacks the running API and fuzzes the parsers, in one command.
- **[nodoka](https://github.com/sundarshahi/nodoka)**: keeps your laptop usable while builds, dev servers and agents run.

**Agents and LLMs**

- **[llm-gateway](https://github.com/sundarshahi/llm-gateway)**: Claude and Gemini behind your own server, with OAuth, caching and JSON-schema output. Go.
- **[drydock](https://github.com/sundarshahi/drydock)**: 19 agents that take a product from idea to launch inside Claude Code.
- **[heatsink](https://github.com/sundarshahi/heatsink)** and **[swarfkit](https://github.com/sundarshahi/swarfkit)**: one cools down a laptop that agents are cooking, the other clears the disk space old git worktrees leave behind.

**Papers**

- **[Undo-first exploration for ARC-AGI-3](https://github.com/sundarshahi/undo-first-arc-agi-3)**: an agent that learns which moves it can take back and tries those first. ARC Prize 2026.
- **[Run the Real Tests](https://github.com/sundarshahi/gemma4-agents-rarely-lose-a-fix)**: do Gemma 4 coding agents ever pass the tests and then hand in something worse? 298 runs, scored step by step. [DOI](https://doi.org/10.5281/zenodo.24050355)

**Earlier**: [image-kit](https://github.com/sundarshahi/image-kit), [unboilr](https://github.com/sundarshahi/unboilr), [i18n-sheet](https://github.com/sundarshahi/i18n-sheet), [detect-autofill-react](https://github.com/sundarshahi/detect-autofill-react), and a free [MBBS entrance practice app](https://sundarshahi.github.io/mecee-bl-2083/) for students in Nepal.

Google Cloud Professional Cloud Architect. [Portfolio](https://sundarshahithakuri.com.np/) · [LinkedIn](https://www.linkedin.com/in/sundarshahi) · [Book a call](https://cal.com/sundarshahi/30min)
