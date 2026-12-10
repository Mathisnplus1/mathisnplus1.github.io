---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

---
## UNCL - A Spoonerism Engine for French
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>Jul. 2026 - Dec. 2026<br>
    <b><a href="https://uncl-web.web.app">UNCL</a></b> generates French spoonerisms (<i>contrepèteries</i>): it swaps sounds in a sentence to form a new one made of real, correctly spelled words, with <b>no neural network</b>. The search uses <b>dynamic programming</b>: I extended a <b>meet-in-the-middle</b> algorithm to weighted word segmentation over a trie, with exact pruning, then rerank candidates with a <b>Viterbi</b> pass under a grammar model. The expected answer now ranks first for 137 of 237 known spoonerisms, against 74 before. To improve French phonemization, I built an <b>agentic loop</b> where an LLM agent edits the phonetic rules under <b>anti-overfitting</b> guardrails: held-out accuracy rose from 79.8% to 92.9% while the rule set shrank from 182 to 71 rules.</p>
  </div>
  <div style="flex: 1;">
    <img src="/images/UNCL.png" alt="UNCL web app" style="max-width: 95%;">
  </div>
</div>
[[Try it](https://uncl-web.web.app)]


---
## CogGames - National Research Initiative for Cognitive Science
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>Jun. 2024 - 2026<br>
    As an active participant of <b><a href="https://www.inshs.cnrs.fr/fr/evenement/coggames-24h-de-prospectives-en-cognition">CogGames</a></b>, a French national research initiative in <b>cognitive science</b>, I took part in conferences, workshops, and meetings bringing together neuroscientists, AI researchers, linguists, experimental psychologists, and philosophers. I <b>coordinated and wrote an interdisciplinary paper</b> surveying synergies between <b>AI and cognitive science</b> (with 7 researchers), and <b>co-authored a second paper</b> on language in cognitive science. Both papers have been <b>published in <i>Intellectica</i></b> (vol. 84, 2026). My contribution focused on (1) what current language and reasoning models lack compared to human capabilities, and (2) the extent to which advances in LLMs do, or do not, constitute a break from traditional cognitivist theories of language.</p>
  </div>
</div>
[[Paper - AI and Cognition](https://intellectica.org/en/artificial-intelligence-and-cognition-between-functional-performance-and-structural-limitations)] [[Paper - Language in Cognitive Science](https://intellectica.org/en/contemporary-theoretical-issues-cognitive-science-investigation-based-concept-language)]


---
## Probabilistic Multivariate Gaussian Distance for Uncertainty-Aware Learning
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>
      In this work we introduce a custom distance metric for <b>non-parametric supervised learning</b> algorithms when each data sample comes as a collection of pairs of means and standard deviations, rather than a single fixed vector. Unlike traditional metrics such as Euclidean distance, this approach accounts for <b>uncertainty</b> and variability in each feature, making it more robust to fluctuations. By leveraging variance as informative data, the metric can better discriminate between stable and volatile samples, improving on classic algorithms performances in contexts where <b>distributional information matters</b>.
    </p>
    <div style="text-align: center; margin-top: 15px;">
      <img src="/images/custom_knn.png" alt="custom_knn" style="max-width: 80%; display: inline-block;">
    </div>
  </div>
</div>

[[Paper](/files/custom_knn.pdf)]


---
## Graph Signal Processing
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>Investigation of Graph Signal Processing (GSP) applied to analysing brain fMRI data. In collaboration with <a href="https://fr.linkedin.com/in/ines-vati">Ines Vati</a>, we leveraged GSP along with other <b>time series</b> analysis tools to predict how much subjects liked pictures shown to them during <b>fMRI</b> recordings. For a 3-class classification task, our best approach achieved a 40% accuracy, which is slightly above random chance. This approach involed adapting Dynamic Time Warping metric to a series of features obtained through the <b>graph Fourier transform</b>. This project highlighted the critical need to <b>collaborate with experts</b> to successfully conduct such subtle analysis.</p>
  </div>
  <div style="flex: 1;">
    <img src="/images/MVA_GSP.png" alt="MVA_GSP" style="max-width: 95%;">
  </div>
</div>
[[Paper](/files/MVA_GSP.pdf)] [[GitHub](https://github.com/InesVATI/TimeSeries-GraphSignalProcessing)] [[Data](https://arxiv.org/abs/1809.01281)]

---
## Brain Connectome
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>Study of the limitations of a novel <b>Riemannian method</b> for inferring <b>brain connectomes</b> from Diffusion Weighted Imaging (DWI) data, aiming to enhance method's ability to handle <b>fiber crossings</b> effectively. This framework is intended to improve individual <b>tractography</b> methods but still yield doubtable results due to noise in DTI data, when it comes to build a robust average connectome atlas.</p>
  </div>
  <div style="flex: 1;">
    <img src="/images/MVA_brain_connectome.png" alt="MVA_brain_connectome" style="max-width: 95%;">
  </div>
</div>
[[Paper](/files/MVA_brain_connectome.pdf)] [[GitHub](https://github.com/aarentai/Metric-Cnn-2D-IPMI/tree/main)]

---
## Mathematical Olympiads
<div style="display: flex; align-items: center;">
  <div style="flex: 1; text-align: justify; margin-right: 20px;">
    <p>I spent my free-time during my last 2 years of highscool studying <b>autonomously</b> Olympiad mathematics, on <a href="https://www.mathraining.be">Mathraining</a>. I've took <b>additional courses</b> and attended a summer school to deepen my understanding. In addition, I founded a mathematics club at my high school where I <b>taught Olympiad maths</b> to other students. I’ve also competed in several <b>contests</b>, and I am proud to have been selected by the <a href="https://maths-olympiques.fr/">POFM</a>, the French organization responsible for preparing students for the <a href="https://www.imo-official.org/">International Mathematical Olympiad</a> (IMO)</p>
  </div>
  <div style="flex: 1;">
    <img src="/images/POFM.png" alt="POFM" style="max-width: 95%;">
  </div>
</div>
[[Mathraining Profile](https://www.mathraining.be/users/1547)] [[Results](https://maths-olympiques.fr/wp-content/uploads/2018/10/R%C3%A9sultats_coupe_automne_2018.pdf)]

---