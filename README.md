# Thought Weaver

A simple web app that helps turn messy ideas into something more organized or creative.  
You type in random thoughts, notes, or story ideas and it can:

- Organize them into structured notes
- Turn them into a short story
- Build out a character profile
- Expand or improve an idea
- Continue a story you already started

Everything runs locally through Ollama.

---

### Features
- Clean, minimal interface
- Multiple creative modes
- Export the final result as a .txt file
- Works fully offline once Ollama is running

---

### How to Run

1. Install [Ollama](https://ollama.com)
2. Pull the model:
   ```bash
   ollama pull qwen3:14b-q4_K_M
3. Make sure Ollama is running in the background
4. Open thought-weaver.html in your browser

Note: 
This only works on a machine that has Ollama installed and the model pulled. 
It’s not meant to be a live public demo, it’s a personal tool I built to experiment with local models.
