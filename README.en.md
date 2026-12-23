<p align="center">
  <img src=".github/assets/banner.png" alt="antispam: fraudulent SMS detection" width="100%">
</p>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-a97ff2?style=flat-square&logo=python&logoColor=white&labelColor=140f24" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-random%20forest-22d3ee?style=flat-square&logo=scikitlearn&logoColor=white&labelColor=140f24" alt="scikit-learn">
  <img src="https://img.shields.io/badge/NLTK-TF--IDF-f4f4f5?style=flat-square&labelColor=140f24" alt="NLTK">
  <img src="https://img.shields.io/badge/master's-project-a97ff2?style=flat-square&labelColor=140f24" alt="Master's project">
</p>

<h3 align="center">A suspicious text? Paste it, the machine tells you if it is genuine, advertising or a trap.</h3>

---

## The story

*Smishing* is phishing by text message: a fake parcel, a fake bank, a link that steals credentials. During his master's in computer security, Damien built a tool that takes a message, translates it to English, cleans it, then sorts it into three families: **ham** (genuine), **spam** (advertising) or **smishing** (phishing attempt). The answer comes with statistics and word clouds comparing the message with the training set.

## Preview

<p align="center"><img src=".github/assets/speed-check.jpg" alt="The Speed Check screen" width="90%"></p>

<sub>The interface served locally, without the analysis server.</sub>

## How it works

```mermaid
flowchart TD
    U["Web page<br/>index.html"] -->|"POST JSON<br/>type speed-check"| S["HTTP server<br/>port 12345"]
    S --> Q{"Free ticket?"}
    Q -->|no| W["Reply: please wait,<br/>estimated waiting time"]
    Q -->|yes| T["Translation<br/>to English"]
    T --> P["NLTK cleaning<br/>lemmas, stop words"]
    P --> M1["Text model<br/>TF-IDF + random forest"]
    P --> M2["Statistical model<br/>characters, words, sentences"]
    M1 --> R["Rounded average<br/>ham · spam · smishing"]
    M2 --> R
    R --> V["Result + word clouds<br/>+ histograms"]
    V --> U
```

- **Two opinions are better than one.** A first model reads the text (TF-IDF over 3,000 terms), a second only looks at the shape (number of characters, words, sentences). Their predictions are averaged then rounded to one of the three families.
- **Tree size picked automatically.** At start-up, several forest sizes are tried and the one with the lowest error on a validation set is kept.
- **Waiting queue.** The server hands out at most 10 tickets and caps concurrent analyses; beyond that it replies with an estimated waiting time.
- **PDF report.** The page can export the result as a PDF (jsPDF, html2canvas).

## Project status

Only the **Speed Check** mode (one message) is wired end to end. The *History*, *Profil Analise* and *Full discursion check* tabs exist in the interface and in the request format, but their server-side handling was never written.

## Run

The dataset is not versioned: you need a `sms_datasets/sms_dataset.csv` file with `label` (`ham`, `spam`, `smishing`) and `message` columns.

```bash
pip install numpy pandas seaborn matplotlib nltk wordcloud scikit-learn googletrans
mkdir -p visualizations          # skips the dataset charts generation on first launch
python server_and_analyser.py    # listens on port 12345 of the machine
```

Then open `index.html` in a browser, on the same machine or network.

## Structure

```
server_and_analyser.py   dataset preparation, training, HTTP server
index.html               interface (tabs, sending, display, PDF export)
style.css, assets/       styles and backgrounds
```

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Designed and built by <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Benin</sub>
</p>
