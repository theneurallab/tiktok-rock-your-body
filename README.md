# Rock Your Body Lyrics Display

A Python-based iPhone-style lyrics display app that creates an interactive, animated lyrics experience in your web browser. This project generates an iPhone mockup with real-time typing animation for the song "Rock That Body".

## Requirements

- Python 3.6+
- Web browser (Chrome, Safari, Firefox, etc.)
- A Mobile View Extension with your IDE

## Installation

1. Fork this repository: `https://github.com/theneurallab/tiktok-rock-your-body.git`

2. Clone your forked repository (replace YOUR_USERNAME with your actual GitHub username):

```bash
git clone https://github.com/YOUR_USERNAME/tiktok-rock-your-body.git
cd tiktok-rock-your-body
```

## Usage

Run the code using the following command:

```bash
python main.py
```

The script will:

1. Generate an HTML file (`iphone_lyrics.html`) with the complete app
2. Automatically open it in your default web browser
3. Start the lyrics animation immediately
4. (Optional) You can use a Mobile View Extension with your IDE to view the lyrics on a phone screen.

## Project Structure

```
tiktok-rock-your-body/
├── main.py                    # Main Python script
├── index.html                 # Static HTML version (optional)
├── script.js                  # JavaScript for animations
├── styles.css                 # CSS styling
├── package.json               # Node.js dependencies (if extending)
├── iphone_lyrics.html         # Generated output file
└── README.md
```

Made with ❤️ by [Neural Lab](https://theneurallab.com)
