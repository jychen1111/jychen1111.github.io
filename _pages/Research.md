---
layout: single
permalink: /Research/
author_profile: true
redirect_from:
  - /Research
---

{% include base_path %}

<style>
    /* 强制拓宽本页面的主内容区域 */
    .page__inner-wrap {
        max-width: 100% !important;
    }

    /* 保留：为你名字创建的专属样式 */
    .my-name {
        color:#2563eb; /* depart蓝 */
        font-weight: 700;  /* 粗体 */
        font-style: italic;
    }

/* Publication hierarchy: keep the existing page, cards, font and palette. */
.reference-card .paper-title {
  margin: 0 0 0.45rem;
  padding: 0;
  border: 0;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 700;
  line-height: 1.5;
}
.reference-card .paper-authors {
  margin: 0 0 0.2rem;
  font-size: 0.9rem;
}
.reference-card .paper-meta {
  margin: 0 0 0.45rem;
  font-size: 0.85rem;
  line-height: 1.6;
}
.reference-card .paper-translation {
  margin: 0;
  font-size: 0.85rem;
  line-height: 1.6;
  font-weight: 400;
}
.reference-card .corresponding-note {
  font-size: 0.85em;
  font-weight: 700;
}
.abstract-details summary:focus-visible,
.publisher-link:focus-visible,
.pdf-link:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 4px;
}

.reference-card .paper-authors {
  font-weight: 400;
}
.reference-card .paper-author-self {
  color: #2563eb;
  font-weight: 400;
}
</style>

<style>
.reference-card {
  backdrop-filter: blur(8px);
  background: rgba(255, 255, 255, 0.3);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.4);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  padding: 1rem 1.2rem;
  margin-bottom: 1.2rem;
  transition: transform 0.3s ease;
}

.reference-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
}

.reference-card p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.6;
  color: #1f2937; /* slate-800 */
}

.article-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.9rem;
  margin-top: 0.85rem;
}

.abstract-details summary,
.publisher-link,
.pdf-link {
  display: inline-flex;
  align-items: center;
  padding: 0;
  border: 0;
  background: transparent;
  color: #2563eb !important;
  font-size: 0.88rem;
  font-weight: 400;
  line-height: 1.2;
  text-decoration: none !important;
  cursor: pointer;
  transition: color 0.2s ease;
}

.abstract-details summary {
  list-style: none;
}

.abstract-details summary::-webkit-details-marker {
  display: none;
}

.abstract-details summary::after {
  content: "▾";
  margin-left: 0.45rem;
}

.abstract-details[open] summary::after {
  content: "▴";
}

.abstract-details summary:hover,
.publisher-link:hover,
.pdf-link:hover {
  color: #1d4ed8 !important;
  text-decoration: underline !important;
}

.abstract-panel {
  display: none;
  flex-basis: 100%;
  box-sizing: border-box;
  margin: 0.1rem 0 0;
  padding: 0.85rem 1rem;
  border-left: 3px solid #2563eb;
  border-radius: 0 8px 8px 0;
  background: #eff6ff;
  color: #1f2937;
  font-size: 0.93rem;
  line-height: 1.65;
}

.abstract-details[open] ~ .abstract-panel {
  display: block;
}

.zh-title {
  font-size: 0.85em;
  font-weight: 400;
  line-height: 1.5;
}

/* Author-first citation layout. */
.reference-card .paper-authors {
  margin: 0 0 0.35rem;
  color: #1f2937;
  font-size: 0.9rem;
  font-weight: 400;
}
.reference-card .paper-authors strong {
  color: inherit;
  font-weight: 700;
}
.reference-card h2.paper-title {
  margin: 0 0 0.45rem;
  color: #1f2937;
  font-size: 1rem;
  font-weight: 700 !important;
  line-height: 1.5;
}

/* Independent numbering column; all citation content shares one left edge. */
.reference-card {
  display: grid;
  grid-template-columns: 1.5rem minmax(0, 1fr);
  column-gap: 0.7rem;
  align-items: start;
}
.reference-card .paper-number {
  color: #777;
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 400;
  line-height: 1.6;
  font-variant-numeric: tabular-nums;
}
.reference-card .paper-content {
  min-width: 0;
}
@media (max-width: 600px) {
  .reference-card {
    grid-template-columns: 1.1rem minmax(0, 1fr);
    column-gap: 0.45rem;
  }
}
</style>


# Peer-reviewed journal articles

<div class="reference-card">
  <span class="paper-number">6.</span>
  <div class="paper-content">
  <p class="paper-authors"><strong>Chen, J.</strong>, Zeng, W., Mou, Y.</p>
  <h2 class="paper-title">Apolitical Referee or Geopolitical Actor? How AI’s National-Origin Labels Shape Credibility in Politicized Science Communication</h2>
  <p class="paper-meta"><i>Public Understanding of Science</i> · 2026 · Q1 2/111</p>
  <p class="paper-translation" lang="zh-CN">非政治的中立裁判，还是地缘政治行动者？人工智能的国籍标签如何影响政治化科学传播的可信度</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
     <a href="https://journals.sagepub.com/doi/10.1177/09636625261477314" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a> 
      <a href="{{ base_path }}/files/papers/PUS_Apolitical_referee.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">Amid the politicization of science and the globalization of technological applications, does the national-origin label of AI authors affect their perceived credibility? Drawing on the tension between AI as an apolitical referee (machine heuristic) and AI as a geopolitical actor like humans (social identity theory and computers-are-social-actors paradigm), two online experiments were conducted in China to examine the role of author type (human, AI, and human-AI hybrid) and national-origin labels in scientific content with varying degrees of politicization. In a highly politicized context, domestic sources were preferred across all author types, with nationalism amplifying this preference. The effect of AI’s national-origin label was significant but weaker than that for human authors. In low-politicized contexts, the national-origin label no longer significantly affected AI credibility, while foreign humans were perceived as more credible. These findings highlight the intersecting dynamics of the scientific politicization and the public politicized understanding of AI technology.</p>
  </div>
  </div>
</div>


<div class="reference-card">
  <span class="paper-number">5.</span>
  <div class="paper-content">
  <p class="paper-authors"><strong>Chen, J.</strong>, Dai, F., Mou, Y.</p>
  <h2 class="paper-title">AI Claims Authority: How Source and Corrective Strategy Shape Perceived Credibility in Combating Misinformation</h2>
  <p class="paper-meta"><i>Journal of Broadcasting & Electronic Media, 70</i>(5), 863–881· 2026 · Q2 57/227</p>
  <p class="paper-translation" lang="zh-CN">AI宣称权威：信息来源和纠正策略如何影响打击不实资讯时的可信度</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
    <a href="https://doi.org/10.1080/08838151.2026.2674221" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a>
    <a href="{{ base_path }}/files/papers/JBEM_AI_Claims_Authority.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">AI has been increasingly deployed to combat misinformation, yet its credibility remains contested, partly due to overlooking the factor of corrective strategies. This study addresses this gap by conducting a 3 (source: human vs. AI vs. human-AI hybrid) × 2 (corrective strategy: evidence-based vs. authority-based) × 2 (topic: social vs. scientific) mixed-design experiment. Results showed that AI adopting authority-based strategies was associated with decreased credibility, while stronger machine heuristic beliefs and authoritarian personality mitigated this negative effect for AI and hybrid sources. Findings highlight the confounding role of corrective strategies in AI credibility scholarship, offering implications for automated misinformation correction.</p>
  </div>
  </div>
</div>


<div class="reference-card">
  <span class="paper-number">4.</span>
  <div class="paper-content">
  <p class="paper-authors">Zeng, W., & <strong>Chen, J.*</strong> <span class="corresponding-note">(corresponding author)</span></p>
  <h2 class="paper-title">"Love Over Fear": How Nostalgic Songs and Relationship Types Buffer Death Anxiety</h2>
  <p class="paper-meta"><i>Health Communication, 41</i>(6), 1063-1073 · 2026 · Q1 37/227</p>
  <p class="paper-translation" lang="zh-CN">真爱无惧：怀旧音乐何以在不同的关系类型中纾解死亡焦虑</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
    <a href="https://doi.org/10.1080/10410236.2025.2544987" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a>
    <a href="{{ base_path }}/files/papers/HC_Love_Over_Fear.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">The fear of death is a fundamental human anxiety. From the perspective of terror management theory (TMT), this study examines the potential of music to alleviate death anxiety. We conducted a 2 (salience: mortality vs. control) × 2 (song type: nostalgic vs. non-nostalgic) × 2 (relationship type: romantic vs. parent-child) between-subjects factorial experiment with 335 middle-aged participants (ages 35-40) who were married, had children, and had living parents. Multiple interaction effects among mortality salience, nostalgia, and relationship type indicated that romantic songs, especially nostalgic romantic songs, were more effective in reducing death anxiety than parent-child relationship songs. The findings highlight the defensive function of romantic relationship songs within the TMT framework, offering new insights for clinical interventions and public mental health practices aimed at managing death anxiety.</p>
  </div>
  </div>
</div>

<div class="reference-card">
  <span class="paper-number">3.</span>
  <div class="paper-content">
  <p class="paper-authors"><strong>Chen, J.</strong>, & Mou, Y.</p>
  <h2 class="paper-title">Trusting Dating Algorithms in Love and Politics: Algorithmic Belief, Political Partner Vetting, Dating Motivation Types and Emotional Experience</h2>
  <p class="paper-meta"><i>Journal of Information Technology & Politics</i>, 1-15 · 2025 · Q1 46/227</p>
  <p class="paper-translation" lang="zh-CN">在爱与政治间信任算法：算法信念、对伴侣的政治审查、约会动机类型与情感体验</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
    <a href="https://doi.org/10.1080/19331681.2025.2592126" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a>
    <a href="{{ base_path }}/files/papers/JITP_Trusting_dating%20algorithms_in_love_and_politics.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">Online dating offers users with different political affiliations opportunities to meet, triggering a growing need for political partner-vetting to maintain political homophily, as shared political affiliations hint that they have similar views on social affairs and similar moral foundations. Meanwhile, dating algorithms are likewise screening potential partners based on similarity matching. Therefore, there is a tension between users’ beliefs in the algorithm’s capacity to identify a compatible mate (defined as algorithmic belief) and their information-seeking behavior of partner-vetting. This study examines this association and its emotional outcomes among users with different mixed dating motivations. With the nationally representative data from the Pew Research Center, we clustered three motivational types of users: non-love seekers, long-term relationship (LTR) sticklers and balanced users. Non-love seekers’ algorithmic belief is reversely related to political partner-vetting and excitement. LTR sticklers’ algorithmic belief is positively associated with partner-vetting and worse emotional outcomes. This study highlights the negative effects of algorithmic beliefs in online dating, shedding light on how technology and politics work together to influence online intimacy.</p>
  </div>
  </div>
</div>

<div class="reference-card">
  <span class="paper-number">2.</span>
  <div class="paper-content">
  <p class="paper-authors">Zeng, W., <strong>Chen, J.</strong>, Zhou, Y.-X., & Wen, N.</p>
  <h2 class="paper-title">"Beauty Knows No Bounds": Exploring the Influence of Body Size and Content Focus on Women's Body Positivity</h2>
  <p class="paper-meta"><i>Body Image, 55</i>, 101985 · 2025 · Q1 17/223</p>
  <p class="paper-translation" lang="zh-CN">美丽无界限：探索身材和内容焦点对女性身体积极性的影响</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
    <a href="https://doi.org/10.1016/j.bodyim.2025.101985" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a>
    <a href="{{ base_path }}/files/papers/BI_Beauty_knows_no%20bounds.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">Body positivity is a movement that promotes acceptance and appreciation of all body types. While previous research has explored the role of different model body types in promoting body positivity, there is no clear consensus on whether average-sized or plus-sized models would generate more positive outcomes. Moreover, most studies have focused on Western populations, leaving a gap in understanding within non-Western contexts. Average-sized models are often associated with assimilation effects, whereas plus-sized models are linked to downward comparison effects. Firstly, this study compared the influence of average-sized versus plus-sized models on body appreciation. Secondly, it also investigated how content focus—either aesthetic or functionality-based—influences body appreciation, and whether body size and content focus interact. Finally, the study explored the moderating role of self-esteem in shaping women's responses to model body size and content focus. Based on a 2 (average vs. plus-sized model) × 2 (aesthetic vs. functionality-focused content) experiment with 354 Chinese women, the findings showed that plus-sized models led to higher levels of body appreciation. Although content focus alone did not yield significant differences, an interaction effect emerged: plus-sized models paired with aesthetic-focused content led to greater body appreciation than the same content presented with average-sized models. Additionally, the study revealed a moderating effect of self-esteem on women's preferences for models and content. Women with high self-esteem preferred average-sized models and aesthetic-focused content, while those with low self-esteem favored plus-sized models and functionality-focused content. These findings have practical implications for promoting positive body image among women.</p>
  </div>
  </div>
</div>

<div class="reference-card">
  <span class="paper-number">1.</span>
  <div class="paper-content">
  <p class="paper-authors"><strong>Chen, J.</strong>, Zeng, W., & Mou, Y.</p>
  <h2 class="paper-title">Nationalism Meets Machine Heuristics: Investigating the Effect of AI’s “Nationality” on the Perceived Credibility of AIGC</h2>
  <p class="paper-meta"><i>Technology in Society, 83</i>, 103032 · 2025 · Q1 1/275</p>
  <p class="paper-translation" lang="zh-CN">民族主义遇上机器启发式：探索AI的“国籍”对AIGC感知可信度的影响</p>
  <div class="article-actions">
    <details class="abstract-details">
      <summary>Abstract</summary>
    </details>
    <a href="https://doi.org/10.1016/j.techsoc.2025.103032" target="_blank" rel="noopener noreferrer" class="publisher-link">Publisher ↗</a>
    <a href="{{ base_path }}/files/papers/TIS_Nationalism_meets%20machine_heuristics.pdf" target="_blank" rel="noopener noreferrer" class="pdf-link">PDF ↗</a>
    <p class="abstract-panel">Against the backdrop of politicizing science and technology, it has nevertheless become a common practice to employ AI tools in political communication. This study delves into the tension between the supposedly high credibility of AI-generated content (AIGC) with its perceived objectivity and the potentially devastating impact of politicized tools. Specifically, we investigate the disparities in the perceived credibility of AIGC, stemming from various source types and nationalities. Using an online experiment conducted in China, we found that Chinese AI sources and human-AI hybrid sources with consistent Chinese national identity were perceived as more credible than their foreign (American) counterparts, whose effects were fully mediated by machine heuristics. In contrast, less credibility was directly attributed to human-AI hybrid sources with inconsistent human-AI nationalities (e.g., a Chinese journalist using American AI). Furthermore, although foreign sources were generally seen as less credible, the presence of AI in the source moderated this negative effect. These findings indicated users' perceptions of the political dimensions of AI technology.</p>
  </div>
  </div>
</div>

***

# Working in progress
   
1. Yan, X. F., **Chen, J.**, Chen, Z., & Wang, C. J. (*Reject & Resubmit*). Is a Diverse and Different Life a Happier Life? Analyzing Digital Media's Impact on Subjective Well-being.

2. **Chen, J.**, Zhu, L., & Li, X. (*Under Review*). How AI Authorship Shapes News Avoidance and the “News-Finds-Me” Effect.

3. **Chen, J.**, & Wu, T.-Y. (*Revise & Resubmit*). Unveiling AI’s Environmental Costs to the Public: Psychological Distance, Source, and Usage Context in Norm Activation and Sustainable Intentions.

***

# Selected conference paper

<!-- **Chen, J.**, & Wu, T.-Y. (2026, August). Unveiling AI’s Environmental Costs to the Public: Psychological Distance, Source, and Usage Context in Norm Activation and Sustainable Intentions. *Paper to be presented at the 109th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, New Orleans, Louisiana, USA.--> 

- **Chen, J.**, Zeng, W., & Mou, Y. (2026, August). Machine Authorship in the Out-Group? Investigating the Nationality Effect on the Perceived Credibility of (Un)politicized AI-Generated Science Messages. *Paper to be presented at the 109th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, New Orleans, Louisiana, USA. 

<!-- 3. **Chen, J.**, Zhu, L., & Li, X. (2026, August). Novel Hard News or Stilted Soft News? How AI Authorship Shapes News Avoidance and the “News-Finds-Me” Effect. *Paper to be presented at the 109th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, New Orleans, Louisiana, USA. --> 

<!-- 4. **Chen, J.**, Chen, J., & Li, X. (2026, August). Harvesting Legitimacy and Avoiding Risk: Strategic Coupling of Political and Scientific Discourses in Chinese Media. *Paper to be presented at the 109th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, New Orleans, Louisiana, USA. --> 

- **Chen, J.** (2025, August). Algorithmic Dating while Artificially Vet Political Profiles? Moderation Effects of Dating Motivations Types. *Paper presented at the 108th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, San Francisco, California, USA.

<!-- 6. **Chen, J.** (2025, August). COVID-19 or Pandemic? How Scientific and Political Discourse in Chinese National Media Constructs Memory of The Influenza Epidemic (2019-2023). *Paper presented at the 108th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, San Francisco, California, USA.--> 

<!-- 7. Zeng, W., & **Chen, J.** (2025, August). "Love Over Fear": How Nostalgic Popular Songs and Relationship Types Buffer Death Anxiety. *Paper presented at the 108th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, San Francisco, California, USA.--> 

- **Chen, J.** (2025, July). Unpacking the Blackbox of Uncanny Valley: Examining the Desirable Effect of Eerie AIGC Images in Persuasion. *Paper presented at the 60th Anniversary of the School of Journalism and Communication of The Chinese University of Hong Kong (CUHK) and Postgraduate Student Conference*, Hong Kong.

- Mou, Y., **Chen, J.**, & Dai, F. (2025, June). Racing between Machine Heuristics and Authority Heuristics: The Effect of AI Sources on Correcting Scientific Misinformation in Fact-checking and Rumor-debunking. *Paper presented at the 75th Annual International Communication Association Conference (ICA)*, Denver, Colorado, USA.

<!-- 10. **Chen, J.**, Dai, F., & Mou, Y. (2025, June). AI Fact-checking or rumor-debunking? Assessing the Impact of Source, Genre Type, and Heuristic Thinking on Correction Credibility. *Paper to be presented at the 75th Annual International Communication Association Conference (ICA)*, Denver, Colorado, USA.--> 

<!-- 11. Yan, X. F., **Chen, J.**, Chen, Z., & Wang, C. J. (2025, June). Is a Diverse and Different Life a Happier Life? Analyzing Digital Media's Impact on Subjective Well-being. *Paper to be presented at the 75th Annual International Communication Association Conference (ICA)*, Denver, Colorado, USA.--> 

<!-- 12. Zeng, W., **Chen, J.**, & Wen, N. (2025, June). Mortality or Freedom? Integrating Terror Management Health Model and Psychological Reactance to Promote Successful Aging. *Paper to be presented at the 75th Annual International Communication Association Conference (ICA)*, Denver, Colorado, USA. --> 

- Zeng, W., **Chen, J.**, Wen, N., & Zhou, Y. (2024, November)."Beauty Knows No Bounds": Exploring the Influence of Body Size and Content Focus on Women's Body Positivity. *Paper presented at the 110th Annual Conference of National Communication Association (NCA)*, New Orleans, LA, USA.

- **Chen, J.**, & Zeng, W. (2024, August). When Nationalism Meets Machine Heuristics: Investigating the Effect of AI’s “Nationality” on the Perceived Credibility of AIGC. *Paper presented at the 107th Annual Conference of the Association for Education in Journalism and Mass Communication (AEJMC)*, Philadelphia, PA, USA. <span class="my-name">*Best Student Paper Award*</span>

- Yan, X. F., **Chen, J.**, Zhang, Y., Yan, L., & Wang, C. J. (2024, July). Is Media More Beneficial for Common Life? Media, Behavioral Commonness, and Subjective Well-being. *Paper presented at the 26th Annual Conference of International Association for Media and Communication Research (IAMCR)*, Christchurch, New Zealand.

<!-- 16. **Chen, J.**, & Chen, Y. (2024, July). Embedded Empowerment: How China's Sexual Minorities Use Online Participatory Media to Struggle for Visibility. *Paper presented at the 26th Annual Conference of International Association for Media and Communication Research (IAMCR), Christchurch*, New Zealand.--> 

- Dai, F., & **Chen, J.** (2024, June). Fact-checking is fact-checking? A comparative analysis of four Chinese fact-checking organizations. *Paper presented at the 74th Annual International Communication Association Conference (ICA)*, Gold Coast, Australia.

- **Chen, J.**, Lin, L., & Deng, Y. (2022, May). How to investigate the truth in Chinese online space: a case from the practice by fact-checkers in Nanjing University. *Paper presented at the 19th Annual Chinese Internet Research Conference (CIRC)*, Hong Kong (online due to the pandemic).
