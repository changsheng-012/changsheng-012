<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/day.svg">
  <img src="./profile.svg" width="100%" alt="Raj Patel · Machine learning and network security. A fox in headphones says hello from behind a laptop.">
</picture>

I’m **Raj**, a Computer Science and Engineering student at **Nirma University** (B.Tech., 2028). I study how machine learning detects network attacks. I also build interactive tools that show why a packet dropped or a security alert fired.

I’m open to **summer and winter internships** and **full-time roles after graduation**.

[**View my portfolio**](https://changsheng-012.github.io/) · [Offline portfolio & demos (ZIP)](https://github.com/changsheng-012/changsheng-012.github.io/raw/refs/heads/main/Raj_Patel_Portfolio.zip) · [Connect on LinkedIn](https://www.linkedin.com/in/raj-patel-896723308/)

## What happened to packet #70?

<a href="https://changsheng-012.github.io/switchyard/"><img src="./assets/switchyard.svg" align="left" width="96" alt="Open Switchyard’s interactive lab"></a>

[**Switchyard**](https://github.com/changsheng-012/switchyard) &nbsp;·&nbsp; Python, Ryu, OpenFlow 1.3 and Mininet

A video call and a download share a 5 Mbps link. [Switch the queue policy](https://changsheng-012.github.io/#switchyard) and see what happens to the same video packet.

<br clear="left">

<details>
<summary><strong>See what changed in the Linux experiment</strong></summary>

I ran three pairs of ten-second trials with a 3 Mbps UDP stream and a TCP transfer. The two flows shared the same switch port.

| Receiver measurement | Shared queue | Priority queues |
| --- | ---: | ---: |
| UDP packets lost | 38 of 9,375 | 0 of 9,375 |
| Mean TCP throughput | 1.856 Mbps | 1.800 Mbps |

The [packet replay](https://changsheng-012.github.io/switchyard/) uses a simulation. The table shows [iperf3 measurements and OpenFlow counters](https://github.com/changsheng-012/switchyard/blob/main/evidence/receiver-results.txt) from the [Mininet run](https://github.com/changsheng-012/switchyard/actions/runs/50808046842).

</details>

<details>
<summary><strong>Try my spam filter</strong> &nbsp; “Free seats at the design workshop” · Inbox, spam or review?</summary>

**Needs review.** In the Campus Library example, the word *free* triggers a keyword rule. The words *workshop* and *library* push the classifier towards ordinary mail. When the two checks disagree, MailLens leaves the decision to you.

[Inspect the word weights in MailLens](https://changsheng-012.github.io/maillens-spam-filter/)

</details>

## Research

`Published` &nbsp; **ICTCS 2026** · Ahmedabad, India · 16 December 2026

[**Comparative Evaluation of Machine Learning and Deep Learning Approaches for Attack Detection in the Internet of Medical Things (IoMT)**](https://11thinternationalconferenceonict.sched.com/event/2kL7C/comparative-evaluation-of-machine-learning-and-deep-learning-approaches-for-attack-detection-in-the-internet-of-medical-things-iomt)

My co-authors and I compared six models on medical device traffic from CICIoMT2024. We tested three tasks, from detecting attacks to distinguishing between 19 traffic classes.

`Ongoing` &nbsp; **SecMoE** · Intrusion detection

If only one of six specialist models spots an attack, should the system sound the alarm? I’m studying that trade-off with faculty at Nirma, tracking both missed attacks and false alarms.

## More projects to explore

<p>
  <a href="https://github.com/changsheng-012/cutpath"><img align="left" src="./assets/cutpath.svg" width="80" alt="CutPath firewall reviewer"></a>
  <strong><a href="https://github.com/changsheng-012/cutpath">CutPath</a></strong> &nbsp;·&nbsp; <a href="https://changsheng-012.github.io/cutpath/">Try the firewall review</a><br>
  A request for one database connection opens 24 permissions. Trace the rule that allowed all 24, then narrow it to the one approved connection.
  <br clear="left">
</p>

<p>
  <a href="https://github.com/changsheng-012/retest-ledger"><img align="left" src="./assets/retest.svg" width="80" alt="Retest Ledger repository"></a>
  <strong><a href="https://github.com/changsheng-012/retest-ledger">Retest Ledger</a></strong> &nbsp;·&nbsp; <a href="https://changsheng-012.github.io/retest-ledger/">Live demo</a><br>
  A skipped check can make a security issue look fixed. Inspect the retest history and plan a 45-minute review.
  <br clear="left">
</p>

<p>
  <a href="https://github.com/changsheng-012/maillens-spam-filter"><img align="left" src="./assets/mail.svg" width="80" alt="MailLens repository"></a>
  <strong><a href="https://github.com/changsheng-012/maillens-spam-filter">MailLens</a></strong> &nbsp;·&nbsp; <a href="https://changsheng-012.github.io/maillens-spam-filter/">Try the inbox</a><br>
  See how a Bloom filter and a Naive Bayes classifier read the same email. Change a few words and compare the verdicts.
  <br clear="left">
</p>

<p>
  <a href="https://github.com/changsheng-012/biosphere"><img align="left" src="./assets/worlds.svg" width="80" alt="BioSphere repository"></a>
  <strong><a href="https://github.com/changsheng-012/biosphere">BioSphere</a></strong> &nbsp;·&nbsp; <a href="https://changsheng-012.github.io/biosphere/">Simulate</a><br>
  Scatter food in one world and cluster it in the other. With seed 42, jump from step 119 to 180 and watch the lead change.
  <br clear="left">
</p>

<p>
  <a href="https://github.com/changsheng-012/satya-netra"><img align="left" src="./assets/netra.svg" width="80" alt="Satya Netra repository"></a>
  <strong><a href="https://github.com/changsheng-012/satya-netra">Satya Netra</a></strong> &nbsp;·&nbsp; <a href="https://github.com/changsheng-012/satya-netra/blob/main/docs/walkthrough.md">Walkthrough</a><br>
  Explore 2,400 fictional welfare records. Trace a flagged case back to the rules that put it in the review queue.
  <br clear="left">
</p>

## Toolkit

**Languages** &nbsp; Python · C++ · Java · C · JavaScript<br>
**Machine learning** &nbsp; scikit-learn · TensorFlow · Keras · XGBoost<br>
**Networking** &nbsp; OpenFlow · Ryu · Mininet · Open vSwitch<br>
**Development** &nbsp; Git · Linux · GitHub Actions

## After class

I help organise technical sessions as an executive member of Nirma’s **Cyber Security Club**. I’m learning **Mandarin** and **French** on Duolingo, and I can write in **Korean**.

<details>
<summary><strong>The fox knows three greetings.</strong> &nbsp; Which one did you get?</summary>

In light mode, the fox says **你好** (*nǐ hǎo*) in Mandarin. In dark mode, it says **안녕** (*annyeong*) in Korean. Here’s the French version.

<img src="./assets/salut.svg" width="326" alt="The fox winks and says Salut ! in French.">

</details>
