# degenai

Massage therapist. Self-taught developer. I build tools for accountability, autonomy, and solidarity, on zero budget, with my own hands.

I chose massage therapy because my means of production are my own hands: no prerequisite of someone else's capital. I chose to learn to code because the same principle applies to software. Same philosophy in both domains: own your tools, don't rent someone else's.

---

## Projects

### [Dataset9](https://github.com/degenai/Dataset9)
Forensic audit of the DOJ's Epstein Files (Dataset 9) release. Scraped 13,000 pages of obfuscated government pagination, discovered the DOJ website only exposes ~15% of the actual corpus (77,766 vs. 531,256 files), identified files that appear to have been scrubbed, and found the pagination is an infinite loop cycling to page 184,467,440,737,095,516 (2⁶⁴ ÷ 100). Chapter 2 re-scrape revealed the DOJ pagination actively reshuffles *while you're scanning it*. Public accountability infrastructure: indexing the state of these releases at specific moments in time so that changes, gaps, and anomalies can be tracked and analyzed.

### [aura-farmer](https://github.com/degenai/aura-farmer)
The scraper engine behind the Aura Terminal ([thisisez.com](https://thisisez.com)). Collects the qualitative *gestalt* of anonymous financial discourse (vibes, cope, capitulation, euphoria) from places like /biz/ and feeds it to an LLM for pattern recognition. The premise: sentiment isn't a number, it's a texture, and anonymous forums contain real signal if you can filter the noise. JSON flat-file architecture because it works and I can debug it by opening a file. Currently migrating from Gemini to DeepSeek after a $100 surprise API bill taught me about the importance of cost-controlled inference.

### [thisisez](https://github.com/degenai/thisisez)
Frontend for the Aura Terminal. The goal is a standardized report format that any scraper or signal source can feed into, building toward a multi-source gestalt trader. Not trying to be Bloomberg. Trying to look in places that the most well-staffed, well-capitalized companies aren't looking. Qualitative market intelligence assembled from the collective unconscious of the internet.

### [peoples-elbow](https://github.com/degenai/peoples-elbow)
Source code for [peoples-elbow.com](https://peoples-elbow.com), The People's Elbow: Mutual Aid Massage. Mobile chair massage brought directly to community spaces (card shops, gyms, farmers markets, boutiques), revenue split 50/50 with the host venue. No upselling, no data harvesting, no charity framing. I'm not telling you what to think about the model. I'm just giving you something new to compare things to. First result on Google for "mutual aid massage." Proudly not a charity. The site also carries the [Lead-o-Tron](https://peoples-elbow.com/crm.html), my outreach CRM: it runs in the browser and keeps its data in your own browser or your own Google Drive.

### GREPstein *(in development)*
An experiment in letting a single gumshoe find unique patterns, or otherwise organize their thoughts, within a massive document corpus. Built on Cytoscape.js (chosen for scientific robustness over aesthetics: it came out of bioinformatics, not marketing) with a sql.js/WASM database layer and LLM-powered entity extraction. The co-investigator model: the AI doesn't just display a graph, it helps you *think through* what you're looking at. Named because you're literally grep-ing through a corpus for patterns of power.

### [Diamond Legendz](https://diamondlegendz.com)
Collaborative sandbox shared with a friend. GitHub Pages + Cloudflare. Future plans include self-hosted local LLM inference via Ollama on a dual-Xeon Mac Pro, served through Cloudflare Tunnel, running our own AI infrastructure for the cost of electricity. The name came from my fiancée. The domain stuck around longer than the original idea and found a better purpose.

---

## What connects all of this

Every project here shares a thesis: **a worker can build their own tools.**

Dataset9 exists because the government published half a million documents behind obfuscated pagination, and I wanted to index those releases at specific moments in time and provide analysis so the gaps become visible. GREPstein exists because power networks should be legible to the people subject to them. The Aura Terminal exists because the places where real sentiment lives (anonymous, chaotic, unstructured) are exactly the places that institutional finance doesn't bother to look. The People's Elbow exists because the massage industry runs on PE-backed franchise chains that extract surplus from workers' hands, and a business that uses the same forms but directs proceeds differently is its own kind of proof that the extraction was never necessary.

---

## Stack

Whatever gets it done for the least money:

- **Hosting:** GitHub Pages + Cloudflare free tier. ~$10/year per domain.
- **Data:** JSON flat files. sql.js/WASM when I need queries in the browser.
- **AI:** DeepSeek API (riding the Chinese price war while it lasts), Ollama for local inference.
- **Frontend:** HTML/CSS/vanilla JS. React when absolutely necessary.
- **Hardware:** Dual-Xeon Mac Pro (future local inference), Heltec V3 LoRa nodes (Meshtastic mesh networking).
- **CRM:** the Lead-o-Tron, now part of The People's Elbow. Browser only, data in localStorage or your own Google Drive. The first version was a desktop app ([Lead-o-Tron-5000](https://github.com/degenai/Lead-o-Tron-5000), retired).
- **Rule:** If it costs more than $20/month, I'm doing it wrong.

---

## Background

LMT in Georgia. Chemistry & Culinary Sustainability degree from Kennesaw State, useful as professional camouflage and not much else. Career path: early Bitcoin → homebrew shop (2 years) → brewery → serving → massage school (Spring 2020) → years of building a practice → building something better.

Interested in: Marxist political economy, Žižek, Vonnegut, Debord, Graeber, McKenna. Learning Mandarin. OSRS Grand Exchange trader. Coin roll hunter. Grows horseradish.

---

*"You can safely ignore the arts and sciences. They never helped anybody. Be a sincere, attentive friend of the poor."*<br>
Eliot Rosewater

*Public domain where possible. Built with whatever's at hand.*
