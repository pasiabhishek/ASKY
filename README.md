<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050505,100:404040&height=190&section=header&text=ASKY&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Artificial%20Solutions%20for%20Knowledge%20Yield&descSize=16&descColor=d4d4d4&descAlignY=60&animation=fadeIn"/>

<img src="https://readme-typing-svg.demolab.com?font=Instrument+Serif&size=24&duration=3000&pause=900&color=A3A3A3&center=true&vCenter=true&width=760&lines=Python+Desktop+Assistant;Type+a+command%2C+hear+the+reply;Search+Google%2C+YouTube+%26+Wikipedia" />

<br/>

<a href="https://github.com/pasiabhishek/ASKY"><img src="https://img.shields.io/badge/GITHUB_REPO-050505?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/PYTHON-262626?style=for-the-badge&logo=python&logoColor=white"/></a>
<a href="https://github.com/astral-sh/uv"><img src="https://img.shields.io/badge/UV-404040?style=for-the-badge&logo=uv&logoColor=white"/></a>

</div>

<br/>

## A Simple Python Desktop Assistant.

**ASKY** takes typed commands and replies with text and speech. It opens websites, runs searches, reads short Wikipedia summaries and tells the time.

> Voice input is in progress: the speech recognition function is written but not yet connected.

<br/>

---

## 01 &nbsp; Key Features

| Area | Capabilities |
|:--|:--|
| **Spoken replies** | Text-to-speech with `pyttsx3` |
| **Greeting** | Changes with the time of day |
| **Web** | Opens and searches Google and YouTube |
| **Wikipedia** | Two-sentence topic summaries |
| **Time** | Tells the current time |

<br/>

---

## 02 &nbsp; Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,git,github&theme=dark"/>

</div>

<br/>

| Layer | Technologies |
|:--|:--|
| **Language** | Python 3.14+ |
| **Libraries** | pyttsx3, SpeechRecognition, wikipedia |
| **Tooling** | uv |

<br/>

---

## 03 &nbsp; Commands

| Type | ASKY does |
|:--|:--|
| `open youtube` / `open google` | Opens the site |
| `search cats youtube` | Searches YouTube |
| `search cats google` | Searches Google |
| `wikipedia albert einstein` | Reads a summary |
| `time` | Tells the time |
| `bye`, `exit`, `close`, `shutdown`, `done` | Quits |

<br/>

---

## 04 &nbsp; Project Structure

```text
ASKY/
├── main.py           Assistant logic
├── pyproject.toml    Dependencies
├── uv.lock           Locked versions
└── README.md
```

<br/>

---

## 05 &nbsp; Run Locally

```bash
git clone https://github.com/pasiabhishek/ASKY.git
cd ASKY
uv sync
uv run main.py
```

An internet connection is needed for searches and Wikipedia.

<br/>

---

## 06 &nbsp; Roadmap

- [ ] Connect voice input
- [ ] Improve command parsing
