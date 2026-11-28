# speed-dating-analysis
# You Have 100 Points. Build a Partner.

Everybody has a type, and everybody can recite it on command. Smart. Funny. Kind. "Looks aren't really a big thing for me."

So we checked.

Between 2002 and 2004, Columbia researchers ran 21 speed-dating nights for 541 people. Before anyone sat down, each person split **100 points** across six traits based on how much they mattered in a partner: attractive, sincere, intelligent, funny, ambitious, and shared interests. Then they went on thousands of four-minute dates, rated everyone they met, and said yes or no.

This project compares what people *said* they wanted with who they actually said yes to. Spoiler: the list didn't survive the first date.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/roderliv/speed-dating-analysis/blob/main/Data_Blog_Final_Graphs.ipynb)

📝 **The full blog post is coming soon on Medium.**

---

## What we found

**On paper, men ordered looks and women ordered brains.** Men gave attractiveness 27 of their 100 points. Women put intelligence first at about 21. Shared interests landed near last place for both, which is about to become a problem.

![What people say they want](charts/chart_1a_stated.png)

**Then they met actual people, and the order fell apart.** Intelligence went from a top-two trait to **5th place** for both genders. Shared interests jumped from near-last to **2nd**. Women's #1 pick in practice wasn't brains. It was funny.

![What people rank first isn't what they choose first](charts/chart_2a_rank_slope.png)

**Nobody gets a pass.** Every age, major and career misjudged what they wanted by about the same amount. People also said yes more often to dates who seemed like *them*. And hobbies mattered, just not always the way you'd guess.

**Even a computer couldn't make the list useful.** We trained a machine-learning model to predict matches. Given only what people said before the event, it picked the real match 57% of the time, barely better than a coin flip. Given four minutes of how the two people rated each other, it hit 82%.

![A computer can barely predict a match from what people say](charts/chart_5a_predict_match.png)

---

## What's in here

| File | What it is |
|---|---|
| `Data_Blog_Final_Graphs.ipynb` | Every chart from the blog, in order, with the code and a plain-English explanation of how each one was built |
| `charts/` | All 11 charts as images |
| `data/speed_dating_data.csv` | The dataset |

## Run it yourself

Click **Open in Colab** above, then **Runtime → Run all**. The data loads straight from this repo, so there's nothing to download or set up.

We kept the methods honest: we resampled people (not dates) to measure uncertainty, compared each field of study only with people of the same gender, and tested the model on speed-dating nights it had never seen. If a result could just be luck, the chart fades it out instead of pretending.

## Data

Fisman, R., Iyengar, S. S., Kamenica, E., & Simonson, I. (2006). *Gender Differences in Mate Selection: Evidence From a Speed Dating Experiment.* The Quarterly Journal of Economics. Dataset from [Kaggle](https://www.kaggle.com/datasets/whenamancodes/speed-dating).

## Team

Built by **Livia Roder**, **Jaesang Kim** and **Jayden Wong**.

If you redid the survey tonight, you might want to move a few points off "ambitious" and onto "shares my interests." Or, as we like to put it: someone who'd actually enjoy the same Saturday as you.
