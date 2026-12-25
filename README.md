# AI Manipulation Detector

**My first AI project (March 2025): upload a voice clip, get the words back, and see which persuasion tactics they might use.**

![The upload page](docs/home.png)

## What it does

1. You upload a WAV, MP3 or FLAC file.
2. It turns the speech into text with Google's speech recognition.
3. A ready-made model (`facebook/bart-large-mnli`) scores the text against ten labels, such as guilt-tripping, fear-mongering and scarcity.
4. You get the text, the language, the mood, the labels with their scores, and a PDF report.

It's a Flask app. An earlier version of this page mentioned Whisper, FastAPI and custom-trained models. The app here doesn't use those: `run_whisper.py` was only an experiment.

## Run it

```bash
pip install -r requirements.txt
python app.py      # http://localhost:5000
```

The first start downloads a model of about 1.6 GB. Your audio is sent to Google to be turned into text. The app runs in debug mode, so keep it on your own machine.

## The story

**Why I built it.** I wanted to know if software could spot pressure tactics in sales calls and everyday talk.

**What I learned**

- How to connect a speech model to a text model
- "Manipulation" needs a clear definition, and examples labelled by people, before any model can find it
- A score on a screen looks like proof even when nobody has tested it

**With more time**

- Write down what counts as each tactic and have several people label real examples
- Measure how often the model is wrong before showing anyone a score

**Where it stands.** Finished as a first experiment. The screenshot shows the upload page. I haven't rerun the analysis since 2025, and its results were never tested.

MIT licence. Built by [Aarti Panchal](https://aarti-panchal.site).
