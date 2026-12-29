# Auditory Oddball framework in Python 

This Jupyter notebook provides a basic framework for [Oddball Experimentation](https://en.wikipedia.org/wiki/Oddball_paradigm) using the [Pygame](https://www.pygame.org/wiki/about) package. It presents participants with a sequence of repetitive stimuli, which are infrequently interrupted by a deviant stimulus, so that the participant's reaction to this "oddball" stimulus can be recorded and analyzed.

The motivation for this repo came when I was setting up real-life neuroscience experiments for my [DL-EEG-TES thesis](https://github.com/alexispomares/DL-EEG-TES), and I couldn't find any good Python package to design an auditory oddball paradigm. So I built my own and open-sourced for the neuroscientific community, hope it helps some of you. :)

# How to Use
Ensure that you have correctly installed the Pygame module, and simply run the `src/auditory_oddball.ipynb` notebook. You will be prompted to introduce the Participant ID once at the beginning of the session. After that you can start, pause, stop, or resume it as needed to run your Oddball Experiment. A number of parameters can be specified to achieve any desired paradigm:

- `n_beeps=30`             — Total number of auditory stimuli, per run
- `n_runs=10`              — Total number of runs, per experimental session
- `beep_duration=50`       — Sound duration, in milliseconds
- `silence_duration=1000`  — Interval between sounds, in milliseconds
- `standard_freq=400`      — Main frequency of normal sounds, in Hz
- `oddball_freq=1000`      — Main frequency of odd sounds, in Hz
- `ratio_oddball=0.2`      — Proportion of oddball/standard sounds

<br/>

![Auditory Oddball Recording](/img/auditory-oddball-recording.gif)

## Keep the tone settings with the results

The results table records a response or a miss. If the frequencies change
between sessions, a later reader also needs to know which tone was standard.
This optional cell saves both definitions in a machine-readable [SSTIM](https://w3id.org/sstim)
file. It uses only the setup variables and can run before collecting a participant ID.

Install `sstim==0.5.1` in a Python 3.10+ kernel and run the cell after
defining the settings. Use a new study URL and file name for each design.

```python
from pathlib import Path
import math
import sstim
from rdflib import Graph

base = "https://example.org/studies/oddball-1/"
tones = Graph()
deviants = int(n_beeps * ratio_oddball)
if not 0 < deviants < n_beeps:
    raise ValueError("Check the run length and oddball fraction")
if not math.isfinite(beep_duration) or beep_duration <= 0:
    raise ValueError("Expected a positive duration in milliseconds")

for role, hz, count in [
    ("standard", standard_freq, n_beeps - deviants),
    ("oddball", oddball_freq, deviants),
]:
    if not math.isfinite(hz) or hz <= 0:
        raise ValueError("Expected a positive frequency in Hz")
    tone = sstim.Stimulus(
        base + role + "/", label=role,
        description=f"{count} of {n_beeps} planned beeps per run. Nominal tone before padding.",
    )
    tone.channel("Tone", signal=tone.signal(hz=hz), seconds=beep_duration / 1000)
    tones += tone.graph()

report = sstim.validate(tones, profile="core", version="0.22.0")
if not report.ok:
    raise ValueError(str(report))
with Path("tone-settings.ttl").open("x", encoding="utf-8") as file:
    file.write(tones.serialize(format="turtle"))
```

With the notebook defaults, the key has two separate stimuli, 24 standards
at 400 Hz and six oddballs at 1000 Hz per run, each 0.05 seconds. The
counts use the same truncation as `generate_sounds`. Keep the original
notebook for ramping and padding, and the trial log for order and timing.
The key contains no participant ID or response data.
