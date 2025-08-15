# Jumping Ball Runner — GPT-5 Coding Test

## 📜 Overview

This project was **generated entirely by GPT-5** initially using a single prompt taken from the [OpenAI GPT-5 introduction page](https://openai.com/index/introducing-gpt-5/).  
The goal was to evaluate GPT-5’s efficiency in creating a complete, fun, and playable game **in one shot**.

Prompt: Create a single-page app in a single HTML file with the following requirements:

- Name: Jumping Ball Runner
- Goal: Jump over obstacles to survive as long as possible.
- Features: Increasing speed, high score tracking, retry button, and funny sounds for actions and events.
- The UI should be colorful, with parallax scrolling backgrounds.
- The characters should look cartoonish and be fun to watch.
- The game should be enjoyable for everyone.

## 🧠 Why This Project?

OpenAI announced that GPT-5 is their **strongest coding model to date**, capable of:

- Generating complex front-end projects in one go.
- Handling larger codebases.
- Making design-conscious UI choices (spacing, typography, color balance).
- Producing aesthetically pleasing and functional results without step-by-step guidance.

I wanted to test these claims by **copying one of the example prompts** from their site and running it directly.

## 🎯 Original Prompt from OpenAI

> Create a single-page app in a single HTML file with the following requirements:

> - Name: Jumping Ball Runner
> - Goal: Jump over obstacles to survive as long as possible.
> - Features: Increasing speed, high score tracking, retry button, and funny sounds for actions and events.
> - The UI should be colorful, with parallax scrolling backgrounds.
> - The characters should look cartoonish and be fun to watch.
> - The game should be enjoyable for everyone.

## 🕹️ Game Features

- **Single HTML file** — no extra libraries needed.
- **Parallax scrolling background** for depth.
- **Cartoonish visuals** for a fun, friendly look.
- **Increasing difficulty** over time.
- **High score tracking** in browser storage.
- **Retry button** for instant replay.

## 🛠️ How to Run

1. Download or clone this repository.
2. Open the `jumping-ball-runner.html` file in any modern browser.
3. Play and enjoy!

## 📊 GPT-5 Test Notes

- In Initial attempt the code was produced **in a single prompt** without manual fixes to test GPT-5’s claimed efficiency.
  While GPT-5 generated a playable version, I encountered several issues:

1. Obstacles were larger than the ball’s jump height, making them impossible to clear.
2. The speed increase was very slow, resulting in long gaps before the next challenge.
3. Once the score reached around **245**, the game consistently crashed — likely due to memory buildup from unoptimized game loops and unused objects not being cleared.

In this project, we addressed these difficulties (still using GPT-5 for the fixes) to create a smoother and more enjoyable experience.

- The purpose is **not to showcase my coding**, but to demonstrate **what GPT-5 can do** right out of the box.

**Note:** The crash issue may still occur during extended play sessions because browser-based games can accumulate memory usage if object cleanup is not perfect.

## 📜 License

This project is shared for educational and demonstration purposes.
